# Whop Iframe Authentication - Complete Guide

## Table of Contents
1. [Overview](#overview)
2. [How It Works](#how-it-works)
3. [Prerequisites](#prerequisites)
4. [Setup Instructions](#setup-instructions)
5. [Architecture](#architecture)
6. [Code Implementation](#code-implementation)
7. [Testing](#testing)
8. [Production Deployment](#production-deployment)
9. [Troubleshooting](#troubleshooting)

---

## Overview

This guide explains how authentication works in our app when users access it through Whop marketplace. Users purchase your product on Whop and access it via an iframe embedded in Whop's platform.

### What is an Iframe?

An iframe (inline frame) is an HTML element that embeds another webpage inside your current page. Think of it like a YouTube video embedded on a website - the video player runs inside your site, but it's actually YouTube's code.

**In Whop's case:**
```
┌─────────────────────────────────┐
│ Whop Dashboard                  │
│ ┌─────────────────────────────┐ │
│ │ <iframe src="your-app.com"> │ │
│ │                             │ │
│ │   Your App Runs Here        │ │
│ │                             │ │
│ └─────────────────────────────┘ │
└─────────────────────────────────┘
```

---

## How It Works

### The Complete Flow

```
User clicks "Open App" on Whop
         ↓
Whop loads iframe: /experiences/[experienceId]
         ↓
Whop injects header: x-whop-user-token (JWT)
         ↓
Experience page validates token
         ↓
Check if user has access to product
         ↓
Create/update user in MongoDB
         ↓
Set session cookie: whop_session_user
         ↓
Redirect to: /dashboard/generate
         ↓
User sees dashboard (authenticated)
```

### Why Two Pages?

**Experience Page** (`/experiences/[experienceId]`)
- Entry checkpoint (like airport security)
- Validates authentication token
- Creates user account
- Sets session cookie
- Redirects immediately

**Dashboard** (`/dashboard/generate`)
- Your actual app interface
- Where users spend time
- Uses session cookie for authentication

**Why?** Whop can only inject the authentication token at ONE specific URL - the experience URL you configure in Whop dashboard. So we use it as an entry point, then redirect to the real app.

---

## Prerequisites

### Required Accounts & Tools
- Whop developer account ([dash.whop.com](https://dash.whop.com))
- MongoDB database (local or Atlas)
- Node.js 18+ installed
- Next.js 14+ project

### Required Packages
```bash
npm install @whop-apps/sdk @whop/api @whop-apps/dev-proxy mongoose
```

---

## Setup Instructions

### Step 1: Create Whop App

1. Go to [Whop Developer Dashboard](https://dash.whop.com)
2. Click "Create New App"
3. Fill in app details:
   - Name: "Your App Name"
   - Description: "Your app description"
4. Copy these credentials:
   - **APP_ID** (e.g., `app_RV7NdHMzUkBQM3`)
   - **API_KEY** (e.g., `eCZnOSMCgsn0ATDlxYZR...`)
   - **COMPANY_ID** (e.g., `biz_tvUxVUR9GfjoaM`)

### Step 2: Configure Experience URL

1. In Whop Dashboard → Your App → Experiences
2. Create new experience:
   - Name: "Main App"
   - URL: `https://yourdomain.com/experiences/exp_main`
3. Copy the **Experience ID**

### Step 3: Environment Variables

Create `.env.local` in your project root:

```env
# Whop Credentials
WHOP_API_KEY=your_api_key_here
NEXT_PUBLIC_WHOP_APP_ID=app_xxxxx
NEXT_PUBLIC_WHOP_COMPANY_ID=biz_xxxxx

# MongoDB
MONGODB_URI=mongodb://localhost:27017/yourdb
# Or MongoDB Atlas:
# MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/dbname

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Optional: Dev Mode Bypass
DEV_BYPASS_AUTH=false
DEV_TEST_USER_ID=dev_test_user
```

### Step 4: Update package.json

Add dev script for Whop proxy:

```json
{
  "scripts": {
    "dev": "whop-proxy --command 'next dev'",
    "build": "next build",
    "start": "next start"
  }
}
```

---

## Architecture

### Authentication Methods

Our app supports **two authentication methods**:

#### Method 1: Iframe Context (Primary - Production)
Used when users access via Whop marketplace.

**Token Source:** HTTP header `x-whop-user-token` (JWT)
**Storage:** Session cookie `whop_session_user`
**Flow:**
1. Whop injects token in header
2. Extract userId from JWT `sub` field
3. Validate with Whop SDK
4. Save userId in cookie
5. Redirect to dashboard

#### Method 2: OAuth Flow (Standalone Access)
Used when users access your site directly.

**Token Source:** OAuth authorization code
**Storage:** Cookie `whop_user_token` + MongoDB
**Flow:**
1. User clicks "Login with Whop"
2. Redirects to Whop OAuth page
3. User authorizes
4. Callback receives code
5. Exchange code for access token
6. Store token in DB + cookie
7. Redirect to dashboard

### File Structure

```
your-app/
├── app/
│   ├── experiences/
│   │   └── [experienceId]/
│   │       └── page.tsx          # Entry checkpoint
│   ├── dashboard/
│   │   ├── layout.tsx             # Protected layout
│   │   └── generate/
│   │       └── page.tsx           # Main app
│   └── api/
│       └── whop-auth/
│           ├── login/route.ts     # OAuth initiation
│           ├── callback/route.ts  # OAuth callback
│           └── me/route.ts        # Current user API
├── lib/
│   ├── auth.ts                    # Authentication helpers
│   ├── whop.ts                    # Whop SDK config
│   └── mongodb.ts                 # Database connection
├── models/
│   └── User.ts                    # User schema
└── hooks/
    └── useWhopAuth.ts             # Client-side auth hook
```

---

## Code Implementation

### 1. Whop SDK Setup

**File:** `lib/whop.ts`

```typescript
import { WhopServerSdk } from "@whop/api";

if (!process.env.WHOP_API_KEY) {
  throw new Error("WHOP_API_KEY is not set");
}

if (!process.env.NEXT_PUBLIC_WHOP_APP_ID) {
  throw new Error("NEXT_PUBLIC_WHOP_APP_ID is not set");
}

export const whopSdk = WhopServerSdk({
  appApiKey: process.env.WHOP_API_KEY,
  appId: process.env.NEXT_PUBLIC_WHOP_APP_ID,
});
```

---

### 2. User Model

**File:** `models/User.ts`

```typescript
import mongoose from 'mongoose';

const UserSchema = new mongoose.Schema({
  whopUserId: {
    type: String,
    required: true,
    unique: true,
    index: true,
  },
  email: String,
  username: String,
  name: String,
  avatarUrl: String,
  provider: {
    type: String,
    default: 'whop',
  },
  accessToken: String,
  refreshToken: String,
  credits: {
    type: Number,
    default: 0,
  },
  isWelcomeCreditsGiven: {
    type: Boolean,
    default: false,
  },
  activeMembership: {
    id: String,
    productId: String,
    status: String,
    validatedAt: Date,
    invalidatedAt: Date,
  },
  lastLogin: Date,
}, {
  timestamps: true,
});

export default mongoose.models.User || mongoose.model('User', UserSchema);
```

---

### 3. Experience Page (Entry Checkpoint)

**File:** `app/experiences/[experienceId]/page.tsx`

```typescript
import { validateToken } from "@whop-apps/sdk";
import { headers, cookies } from "next/headers";
import { redirect } from "next/navigation";
import { whopSdk } from "@/lib/whop";
import { connectToDatabase } from "@/lib/mongodb";
import User from "@/models/User";

export default async function ExperiencePage({
  params,
  searchParams,
}: {
  params: Promise<{ experienceId: string }>;
  searchParams: Promise<{ [key: string]: string | undefined }>;
}) {
  const resolvedParams = await params;
  const resolvedSearchParams = await searchParams;
  const experienceId = resolvedParams.experienceId;

  try {
    // Step 1: Extract token from headers or URL params
    const headersList = await headers();
    let userId: string | undefined;

    // Try header token first (production)
    try {
      const result = await validateToken({ headers: headersList });
      userId = result.userId;
      console.log("✅ Validated token from headers");
    } catch {
      // Try dev token from URL (development)
      const devToken = resolvedSearchParams['whop-dev-user-token'];
      if (devToken) {
        const tokenParts = devToken.split('.');
        if (tokenParts.length === 3) {
          const payload = JSON.parse(
            Buffer.from(tokenParts[1], 'base64').toString()
          );
          userId = payload.sub;
          console.log("✅ Extracted userId from dev token");
        }
      }
    }

    // Step 2: Check if userId was extracted
    if (!userId) {
      return (
        <div className="flex items-center justify-center min-h-screen">
          <div className="text-center">
            <h1 className="text-2xl font-bold mb-4">Authentication Required</h1>
            <p className="mb-6">Please access this app through Whop.</p>
            <a href="/api/whop-auth/login" className="btn-primary">
              Login with Whop
            </a>
          </div>
        </div>
      );
    }

    // Step 3: Validate user has access to this experience
    const accessResult = await whopSdk.access.checkIfUserHasAccessToExperience({
      experienceId,
      userId,
    });

    if (!accessResult.hasAccess) {
      return (
        <div className="flex items-center justify-center min-h-screen">
          <div className="text-center">
            <h1 className="text-2xl font-bold mb-4">Access Denied</h1>
            <p className="mb-6">You need an active membership to access this app.</p>
            <a href="https://whop.com" className="btn-primary">
              Get Access
            </a>
          </div>
        </div>
      );
    }

    // Step 4: Create or update user in database
    await connectToDatabase();
    const existingUser = await User.findOne({ whopUserId: userId });

    if (!existingUser) {
      await User.create({
        whopUserId: userId,
        provider: "whop",
        credits: 0,
        isWelcomeCreditsGiven: false,
        lastLogin: new Date(),
        activeMembership: {
          status: "valid",
          validatedAt: new Date(),
        },
      });
      console.log("✅ New user created:", userId);
    } else {
      await User.findOneAndUpdate(
        { whopUserId: userId },
        {
          lastLogin: new Date(),
          "activeMembership.status": "valid",
          "activeMembership.validatedAt": new Date(),
        }
      );
      console.log("✅ User updated:", userId);
    }

    // Step 5: Set session cookie for dashboard pages
    const cookieStore = await cookies();
    cookieStore.set('whop_session_user', userId, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'none', // Required for iframe
      maxAge: 60 * 60 * 24, // 24 hours
      path: '/',
    });

    // Step 6: Redirect to dashboard
    redirect(`/dashboard/generate?experienceId=${experienceId}`);

  } catch (error) {
    // Handle redirect errors (expected)
    if (error instanceof Error && error.message === 'NEXT_REDIRECT') {
      throw error;
    }

    console.error("❌ Error in experience view:", error);
    return (
      <div className="flex items-center justify-center min-h-screen">
        <div className="text-center">
          <h1 className="text-2xl font-bold mb-4">Something Went Wrong</h1>
          <p className="mb-4">Error: {error instanceof Error ? error.message : "Unknown error"}</p>
          <a href={`/experiences/${resolvedParams.experienceId}`} className="btn-primary">
            Try Again
          </a>
        </div>
      </div>
    );
  }
}
```

---

### 4. Authentication Helper

**File:** `lib/auth.ts`

```typescript
import { cookies, headers } from "next/headers";
import { validateToken } from "@whop-apps/sdk";
import { connectToDatabase } from "./mongodb";
import User from "@/models/User";

export async function getCurrentUser() {
  try {
    let userId: string | undefined;
    let isIframeContext = false;

    // Method 1: Check x-whop-user-token header (iframe context)
    try {
      const headersList = await headers();
      const whopUserToken = headersList.get('x-whop-user-token');

      if (whopUserToken) {
        // Decode JWT to get userId
        const tokenParts = whopUserToken.split('.');
        if (tokenParts.length === 3) {
          const payload = JSON.parse(
            Buffer.from(tokenParts[1], 'base64').toString()
          );
          userId = payload.sub;
          isIframeContext = true;
          console.log("✅ Authenticated via x-whop-user-token header");
        }
      } else {
        // Try validateToken for local development
        try {
          const result = await validateToken({ headers: headersList });
          userId = result.userId;
          isIframeContext = true;
          console.log("✅ Authenticated via Whop SDK validateToken");
        } catch {
          console.log("ℹ️ No Whop authentication in headers");
        }
      }
    } catch (error) {
      console.log("ℹ️ Error checking Whop headers:", error);
    }

    // Method 2: Check session cookie (set by experience page)
    if (!userId) {
      const cookieStore = await cookies();
      const sessionUser = cookieStore.get("whop_session_user");

      if (sessionUser?.value) {
        userId = sessionUser.value;
        isIframeContext = true;
        console.log("✅ Authenticated via session cookie");
      }
    }

    // Method 3: Check OAuth cookie (for direct website access)
    if (!userId) {
      const cookieStore = await cookies();
      const token = cookieStore.get("whop_user_token");

      if (token?.value) {
        await connectToDatabase();
        const dbUser = await User.findOne({ accessToken: token.value });
        if (dbUser) {
          userId = dbUser.whopUserId;
          console.log("✅ Authenticated via OAuth cookie");
        }
      }
    }

    if (!userId) {
      console.log("❌ No authentication found");
      return null;
    }

    // Get user data from MongoDB
    await connectToDatabase();
    let dbUser = await User.findOne({ whopUserId: userId });

    // Auto-create user if authenticated via iframe but not in DB
    if (!dbUser && isIframeContext) {
      console.log("🆕 Creating user from iframe context...");

      try {
        // Fetch user details from Whop API
        const response = await fetch(`https://api.whop.com/v5/app/users/${userId}`, {
          headers: {
            'Authorization': `Bearer ${process.env.WHOP_API_KEY}`,
          },
        });

        if (response.ok) {
          const whopUser = await response.json();
          dbUser = await User.create({
            whopUserId: userId,
            username: whopUser.username,
            name: whopUser.name || whopUser.username,
            email: whopUser.email,
            avatarUrl: whopUser.profile_pic_url,
            provider: "whop",
            credits: 2,
            isWelcomeCreditsGiven: true,
            lastLogin: new Date(),
          });
          console.log("✅ User created from Whop API");
        }
      } catch (apiError) {
        console.error("❌ Failed to fetch from Whop API:", apiError);
        // Create minimal user if API fails
        dbUser = await User.create({
          whopUserId: userId,
          provider: "whop",
          credits: 1,
          isWelcomeCreditsGiven: true,
          lastLogin: new Date(),
        });
      }
    }

    if (!dbUser) {
      return null;
    }

    // Update last login for iframe users
    if (isIframeContext) {
      await User.findOneAndUpdate(
        { whopUserId: userId },
        { lastLogin: new Date() }
      );
    }

    return {
      userId: dbUser.whopUserId,
      email: dbUser.email,
      username: dbUser.username,
      name: dbUser.name,
      avatarUrl: dbUser.avatarUrl,
      credits: dbUser.credits,
      isWelcomeCreditsGiven: dbUser.isWelcomeCreditsGiven,
      lastLogin: dbUser.lastLogin,
      activeMembership: dbUser.activeMembership,
    };
  } catch (error) {
    console.error("Error in getCurrentUser:", error);
    return null;
  }
}

export async function requireAuth() {
  const user = await getCurrentUser();
  if (!user) {
    throw new Error("Unauthorized");
  }
  return user;
}
```

---

### 5. Client-Side Hook

**File:** `hooks/useWhopAuth.ts`

```typescript
'use client';

import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then(r => r.json());

export function useWhopAuth() {
  const { data, error, isLoading, mutate } = useSWR('/api/whop-auth/me', fetcher, {
    refreshInterval: 2000, // Refresh every 2 seconds in iframe
    revalidateOnFocus: true,
  });

  return {
    user: data?.user || null,
    status: data?.status || 'loading',
    isLoading,
    isError: error,
    isInIframe: typeof window !== 'undefined' && window.self !== window.top,
    refresh: mutate,
  };
}
```

---

## Testing

### Local Development

1. **Start the dev server:**
```bash
npm run dev
```

The `whop-proxy` automatically runs and injects authentication headers.

2. **Get a dev token:**
   - Go to Whop Dashboard → Your App → Testing
   - Copy the dev user token

3. **Test the experience page:**
```
http://localhost:3000/experiences/test-exp?whop-dev-user-token=YOUR_DEV_TOKEN
```

4. **Check the logs:**
```
✅ Validated token from headers
👤 User ID from token: user_abc123
🔐 Access Check Result: { hasAccess: true }
✅ New user created in DB: user_abc123
✅ Access granted, setting session cookie and redirecting
```

5. **Verify in MongoDB:**
   - Open MongoDB Compass
   - Check your database
   - User document should be created

6. **Test navigation:**
   - After redirect, navigate to different pages
   - Authentication should work everywhere
   - Check cookies in browser DevTools

### Testing Checklist

- [ ] Experience page validates token
- [ ] Access check passes for valid users
- [ ] Access check fails for invalid users
- [ ] User created in MongoDB on first login
- [ ] User updated on subsequent logins
- [ ] Session cookie set correctly
- [ ] Redirect to dashboard works
- [ ] Dashboard pages can read user from cookie
- [ ] API routes can authenticate requests
- [ ] Logout clears cookies

---

## Production Deployment

### Step 1: Deploy Your App

**Vercel (Recommended):**
```bash
vercel deploy --prod
```

**Other platforms:** Deploy as normal Next.js app

### Step 2: Set Environment Variables

In your hosting platform, set:
```
WHOP_API_KEY=your_production_api_key
NEXT_PUBLIC_WHOP_APP_ID=app_xxxxx
NEXT_PUBLIC_WHOP_COMPANY_ID=biz_xxxxx
MONGODB_URI=your_production_mongodb_uri
NEXT_PUBLIC_APP_URL=https://yourdomain.com
```

### Step 3: Update Whop Configuration

1. Go to Whop Dashboard → Your App → Experiences
2. Update experience URL:
```
https://yourdomain.com/experiences/exp_main
```
3. Save changes

### Step 4: Cloudflare Proxy (Automatic)

Whop automatically configures Cloudflare to inject authentication headers for your experience URL. No manual setup needed.

### Step 5: Test Production

1. Go to your Whop product page
2. Purchase or access your product
3. Click "Open App"
4. Should load in iframe and authenticate automatically

---

## Troubleshooting

### Issue: "Authentication Required" Error

**Possible causes:**
1. Token not being sent by Whop
2. Experience URL mismatch
3. Token validation failing

**Solutions:**
- Check experience URL in Whop dashboard matches your deployed URL
- Verify `WHOP_API_KEY` and `NEXT_PUBLIC_WHOP_APP_ID` are correct
- Check browser console for errors
- Review server logs for token validation errors

---

### Issue: Cookies Not Working in Iframe

**Symptoms:** User redirects to dashboard but not authenticated

**Cause:** Browser blocking third-party cookies

**Solution:** Ensure cookie settings:
```typescript
cookieStore.set('whop_session_user', userId, {
  httpOnly: true,
  secure: true,              // Must be true in production
  sameSite: 'none',          // Required for iframe
  maxAge: 60 * 60 * 24,
  path: '/',
});
```

**Also verify:**
- App is served over HTTPS (required for `sameSite: 'none'`)
- No browser extensions blocking cookies

---

### Issue: "Access Denied" for Valid Users

**Possible causes:**
1. User membership expired
2. Experience ID mismatch
3. Product not linked to experience

**Solutions:**
- Check user's membership status in Whop dashboard
- Verify experience ID in URL matches Whop configuration
- Ensure product is properly linked to experience

---

### Issue: User Not Created in Database

**Possible causes:**
1. MongoDB connection failing
2. Schema validation errors
3. Duplicate key errors

**Solutions:**
- Check `MONGODB_URI` is correct
- Verify MongoDB is accessible from your server
- Review server logs for database errors
- Check User model schema matches your MongoDB version

---

### Issue: Dev Token Not Working Locally

**Symptoms:** Token validation fails in development

**Solutions:**
1. Ensure you're using `whop-proxy`:
```bash
npm run dev  # NOT: next dev
```

2. Get fresh dev token from Whop dashboard

3. Check token format (should be JWT with 3 parts)

4. Verify token in URL is not truncated

---

### Debug Mode

Enable detailed logging in `lib/auth.ts`:

```typescript
export async function getCurrentUser() {
  console.log("🔍 Debug: getCurrentUser called");

  // Add console.log at each step
  console.log("🔍 Checking headers...");
  console.log("🔍 Checking cookies...");
  console.log("🔍 Database query...");

  // ... rest of code
}
```

---

## Additional Resources

### Documentation
- [Whop Developer Docs](https://docs.whop.com)
- [Whop SDK Reference](https://github.com/whopio/whop-sdk)
- [Next.js Authentication](https://nextjs.org/docs/authentication)

### Support
- Whop Discord: [discord.gg/whop](https://discord.gg/whop)
- Whop Support: support@whop.com

### Code Repository
- View complete implementation: [Your GitHub Repo]
- Example app: [Your Demo URL]

---

## Summary

### Key Takeaways

1. **Iframe authentication** uses token injection from Whop in HTTP headers
2. **Experience page** is the entry checkpoint that validates and redirects
3. **Session cookies** bridge the authentication from experience page to dashboard
4. **Two methods** supported: Iframe (primary) and OAuth (standalone)
5. **sameSite: 'none'** is required for cross-domain iframe cookies

### Authentication Flow (Quick Reference)

```
User on Whop → Clicks App → /experiences/[id] (with token)
                                    ↓
                            Validate token
                                    ↓
                            Check access
                                    ↓
                            Create/update user
                                    ↓
                            Set cookie
                                    ↓
                            Redirect → /dashboard
```

### Critical Files

1. `app/experiences/[experienceId]/page.tsx` - Entry checkpoint
2. `lib/auth.ts` - getCurrentUser() helper
3. `lib/whop.ts` - Whop SDK config
4. `models/User.ts` - User schema
5. `hooks/useWhopAuth.ts` - Client hook

---

**Last Updated:** 2025-01-31

**Questions?** Open an issue or contact support.
