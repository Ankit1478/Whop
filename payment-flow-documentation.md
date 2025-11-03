# Payment & Webhook Flow Documentation

## Overview
This application uses **Whop** as the payment provider with OAuth authentication and webhook-based credit fulfillment.

---

## Architecture Flow

```
User → Buy Credits Page → Checkout API → Whop Payment Page → Payment Complete
                                                                      ↓
                                                               Whop Webhooks
                                                                      ↓
                                        ┌─────────────────────────────┴─────────────────────────────┐
                                        ↓                                                           ↓
                              payment.succeeded                                    membership.went_valid
                         (Save payment info)                                      (Add credits to account)
```

---

## 1. User Purchase Flow

### Step 1: Select Plan
**File**: `app/dashboard/buy-credit/page.tsx`

**Available Plans**:
| Plan | Price | Credits | Product ID |
|------|-------|---------|------------|
| Starter | $9 | 18 | `prod_WY47NiZJRHvty` |
| Pro | $29 | 60 | `prod_D73mHMRfEVa0h` |
| Studio | $59 | 110 | `prod_91H6a9yQ5d99x` |

**User Action**:
- Clicks "Subscribe Now" button
- Frontend calls `/api/checkout` with selected `product_id`

---

### Step 2: Create Checkout Session
**File**: `app/api/checkout/route.ts:11-55`

**Process**:
1. Authenticate user via `getCurrentUser()`
2. Validate `product_id` from request
3. Map `product_id` to Whop checkout URL:
   ```javascript
   const CHECKOUT_URLS = {
     'prod_WY47NiZJRHvty': 'https://whop.com/job-and-skill-mastery/starter-plan-15-77b0/',
     'prod_D73mHMRfEVa0h': 'https://whop.com/job-and-skill-mastery/pro-plan-f8/',
     'prod_91H6a9yQ5d99x': 'https://whop.com/job-and-skill-mastery/studio-plan/',
   };
   ```
4. Return payment link to frontend
5. User is redirected to Whop's hosted checkout page

**Response**:
```json
{
  "payment_link": "https://whop.com/...",
  "product_id": "prod_D73mHMRfEVa0h",
  "user_id": "user123",
  "email": "user@example.com"
}
```

---

### Step 3: User Completes Payment
- User enters payment details on Whop's secure page
- Whop processes payment
- Whop sends webhooks to application

---

## 2. Webhook Handling

**File**: `app/api/webhooks/whop/route.ts`

### Security
**Lines 9-19**: Webhook validation using Whop's signature
```javascript
const validateWebhook = makeWebhookValidator({
  webhookSecret: process.env.WHOP_WEBHOOK_SECRET!,
});
```

---

### Event 1: `payment.succeeded`
**Lines 26-105**

**Purpose**: Record payment information (no credits added yet)

**Process**:
1. Extract payment data:
   - Payment ID
   - User ID (`data.user_id`)
   - Product ID
   - Amount paid
   - Membership ID
2. Update User document in MongoDB:
   ```javascript
   {
     lastPayment: {
       id: data.id,
       amount: data.final_amount,
       productId: data.product_id,
       membershipId: data.membership_id,
       status: "succeeded",
       date: new Date()
     }
   }
   ```

**Note**: Credits are NOT added in this event - only payment info is saved.

---

### Event 2: `membership.went_valid` ⭐
**Lines 208-282**

**Purpose**: Add credits to user account (main credit fulfillment)

**Process**:

1. **Get credit amount** from mapping (line 223):
   ```javascript
   const PRODUCT_CREDITS_MAP = {
     'prod_WY47NiZJRHvty': 18,
     'prod_D73mHMRfEVa0h': 60,
     'prod_91H6a9yQ5d99x': 110,
   };
   ```

2. **Check for duplicates** (line 226-233):
   ```javascript
   const existingTransaction = await Transaction.findOne({
     whopMembershipId: data.id
   });
   if (existingTransaction) {
     console.log('Already processed, skipping');
     return;
   }
   ```

3. **Update User** (line 236-250):
   - Set `activeMembership` status to "valid"
   - **Increment credits**: `$inc: { credits: credits }`
   - Store membership ID and product ID

4. **Create Transaction record** (line 257-267):
   ```javascript
   {
     userId: user._id,
     whopMembershipId: data.id,
     productId: data.product_id,
     amountPaid: amountPaid,
     currency: "USD",
     creditsAdded: credits,
     status: "completed",
     paymentProvider: "whop"
   }
   ```

5. **Create Credit Log** (line 270-276):
   ```javascript
   {
     userId: user._id,
     type: "purchase",
     creditsChanged: credits,
     description: `Credits added from Whop subscription (${product_id})`
   }
   ```

---

### Event 3: `payment.failed`
**Lines 107-139**

**Process**:
- Update User with failed payment status
- No credits added
- Status set to "failed"

---

### Event 4: Refund
**Lines 141-206**

**Process**:
1. Get credits for the product
2. Find user and calculate new credit balance:
   ```javascript
   const newCredits = Math.max(0, (user.credits || 0) - credits);
   ```
3. Update User with refunded status
4. Create negative CreditLog entry (type: "refund")
5. Update Transaction status to "refunded"

**Note**: Credits cannot go below 0.

---

### Event 5: `membership.went_invalid`
**Lines 284-316**

**Process**:
- Mark membership as invalid
- Update `activeMembership.status = "invalid"`
- Add `invalidatedAt` timestamp
- **Credits are NOT removed**

**Possible actions**:
- Revoke premium features
- Send renewal reminder email
- Update user role to free tier

---

## 3. Database Models

### User Model
**File**: `models/User.ts`

```javascript
{
  whopUserId: String,        // Unique Whop user ID
  email: String,
  credits: Number,           // Current credit balance (min: 0)

  lastPayment: {
    id: String,              // Payment ID from Whop
    amount: Number,          // Amount paid in cents
    productId: String,       // Product purchased
    membershipId: String,    // Whop membership ID
    status: String,          // "succeeded" | "failed" | "refunded"
    date: Date
  },

  activeMembership: {
    id: String,              // Membership ID
    productId: String,       // Product ID
    status: String,          // "valid" | "invalid"
    validatedAt: Date,
    invalidatedAt: Date
  }
}
```

---

### Transaction Model
**File**: `models/Transaction.ts`

```javascript
{
  userId: ObjectId,          // Reference to User
  whopPaymentId: String,     // Whop payment ID
  whopMembershipId: String,  // Unique membership ID (prevents duplicates)
  productId: String,         // Product purchased
  amountPaid: Number,        // Amount in cents
  creditsAdded: Number,      // Credits given
  currency: String,          // Default: "USD"
  status: String,            // "completed" | "pending" | "failed"
  paymentProvider: String,   // Default: "whop"
  rawWebhookData: Object,    // Full webhook payload
  createdAt: Date
}
```

**Indexes**:
- `userId + createdAt` (for user transaction history)
- `whopMembershipId` (unique, prevents duplicate credits)

---

### CreditLog Model
**File**: `models/CreditLog.ts`

```javascript
{
  userId: ObjectId,
  type: String,              // "purchase" | "refund" | "usage"
  creditsChanged: Number,    // Positive for add, negative for deduct
  description: String,
  relatedEntityType: String, // "Transaction"
  createdAt: Date
}
```

---

## 4. Success Page

**File**: `app/thankyou/page.tsx`

**Features**:
- Shows success message
- Auto-redirects to `/dashboard/generate` after 5 seconds
- Static page (credits already added via webhook)

---

## 5. Security Features

### Webhook Validation
- Uses Whop's `makeWebhookValidator` with secret key
- Validates signature from Whop servers
- Prevents fake webhook requests

### Idempotency
- Checks `Transaction.whopMembershipId` before adding credits
- Prevents duplicate credit additions if webhook is retried

### Credit Safety
- Credits cannot go below 0 (enforced in schema and refund logic)
- All credit changes logged in `CreditLog`

---

## 6. Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER JOURNEY                            │
└─────────────────────────────────────────────────────────────────┘

1. User visits /dashboard/buy-credit
   ↓
2. Selects plan (Pro/Studio)
   ↓
3. Clicks "Subscribe Now"
   ↓
4. Frontend → POST /api/checkout
   ↓
5. API returns Whop payment link
   ↓
6. User redirected to Whop checkout page
   ↓
7. User completes payment on Whop
   ↓
┌─────────────────────────────────────────────────────────────────┐
│                      WEBHOOK EVENTS                             │
└─────────────────────────────────────────────────────────────────┘

8. Whop → POST /api/webhooks/whop (payment.succeeded)
   ↓
   - Save payment info to User.lastPayment
   - Status: "succeeded"
   ↓
9. Whop → POST /api/webhooks/whop (membership.went_valid)
   ↓
   - Check for duplicate via Transaction.whopMembershipId
   - Add credits to User.credits
   - Create Transaction record
   - Create CreditLog entry
   ↓
10. User sees success at /thankyou
    ↓
11. Auto-redirect to /dashboard/generate
```

---

## 7. Environment Variables Required

```env
WHOP_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxx
```

---

## 8. Testing Webhooks Locally

1. Use Whop CLI or webhook forwarding tool
2. Ensure webhook endpoint is publicly accessible
3. Verify webhook signature validation is working
4. Test all webhook events:
   - `payment.succeeded`
   - `membership.went_valid`
   - `payment.failed`
   - Refund events
   - `membership.went_invalid`

---

## 9. Monitoring & Logs

**Key Log Messages**:
- `📦 Creating checkout for user...` - Checkout initiated
- `✅ Payment succeeded` - Payment recorded
- `🎉 Membership went valid` - Credits added
- `⚠️ Membership already processed` - Duplicate prevented
- `❌ Payment failed` - Payment failure
- `🔄 Payment refunded` - Refund processed

---

## 10. Troubleshooting

### Credits Not Added
1. Check webhook logs for `membership.went_valid` event
2. Verify `WHOP_WEBHOOK_SECRET` is correct
3. Check Transaction collection for duplicate membership ID
4. Verify product ID mapping in `PRODUCT_CREDITS_MAP`

### Duplicate Credits
- Should not happen due to `whopMembershipId` check
- If occurs, review Transaction records

### Refund Issues
- Ensure credits don't go negative (enforced in code)
- Check CreditLog for refund entries
