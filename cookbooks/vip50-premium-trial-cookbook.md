# VIP50 Premium Trial & Autopilot Trial Cookbook

**Version:** 1.1.0
**Last Updated:** March 13, 2026

How TorlyAI uses the VIP50 invitation program and the 7-day Autopilot trial to onboard existing torly.ai users onto Premium subscriptions. Covers the VIP50 promo codes (50 single-use codes for existing users), the Premium Payment Link (subscribe without logging in), the automatic 7-day Autopilot trial for all new Premium signups, and the email notification lifecycle.

---

## Table of Contents

1. [Overview](#1-overview)
2. [The 7-Day Autopilot Trial](#2-the-7-day-autopilot-trial)
3. [VIP50 Promo Code Program](#3-vip50-promo-code-program)
4. [Premium Payment Link](#4-premium-payment-link)
5. [Sales Workflows](#5-sales-workflows)
6. [Email Notifications](#6-email-notifications)
7. [Desktop App Behavior](#7-desktop-app-behavior)
8. [User Linking & Webhooks](#8-user-linking--webhooks)
9. [Tracking & Reporting](#9-tracking--reporting)
10. [Credential Storage](#10-credential-storage)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Overview

### 1.1 What's New (March 2026)

| Feature | Description |
|---------|-------------|
| **7-day Autopilot trial** | All new Premium signups automatically get 7 days of full Autopilot features (Kanban, AI orchestration, Project Website, JSON export) |
| **VIP50 invitation codes** | 50 single-use promo codes for existing torly.ai users — gives them the first week free on top of the 7-day trial |
| **Premium Payment Link** | Unauthenticated users can subscribe without logging in first, then create an account after payment |
| **Email lifecycle** | 7 transactional emails across the user journey (welcome, subscription, trial, upgrade, payment failure) |

### 1.2 How VIP50 + Autopilot Trial Work Together

```
VIP50 user journey:
  1. User receives VIP50-XXXX code
  2. Clicks Premium Payment Link → enters code → £0 due today
  3. Stripe creates subscription: status=trialing, trial_end=+7 days
  4. Coupon gives 100% off the first payment (duration: once)
  5. Desktop JWT includes trial_plan='autopilot', trial_ends_at=+7 days
  6. User enjoys full Autopilot features for 7 days
  7. After 7 days: trial ends, first payment due — but VIP50 coupon makes it £0
  8. Effective free period: ~2 weeks (7-day trial + 1 week free from coupon)
  9. After ~2 weeks: normal £168/week billing begins

Non-VIP50 Premium user journey:
  1. User subscribes to Premium via pricing page or Payment Link
  2. Stripe creates subscription: status=trialing, trial_end=+7 days
  3. Desktop JWT includes trial_plan='autopilot', trial_ends_at=+7 days
  4. User enjoys full Autopilot features for 7 days
  5. After 7 days: trial ends, first £168 payment charged
  6. Autopilot features locked, upgrade banner shown
```

### 1.3 Pricing Architecture

| Tier | Price | Trial | VIP50 Benefit |
|------|-------|-------|---------------|
| **Premium** | £168/week | 7-day Autopilot trial (all signups) | First week also free (100% off once) |
| **Autopilot** | £3,000/quarter | — | Not applicable (VIP50 is Premium-only) |

---

## 2. The 7-Day Autopilot Trial

### 2.1 How It Works

Every new Premium subscription includes a Stripe-native 7-day trial (`trial_period_days: 7`). During the trial:

- **Stripe side:** Subscription status is `trialing`, no payment charged
- **Server side:** Desktop token endpoint detects `status=trialing` + `trial_end` → injects `trial_plan: 'autopilot'` and `trial_ends_at` into the JWT
- **Desktop side:** `getEffectivePlan()` returns `'autopilot'` instead of `'premium'` → all Autopilot features unlocked

### 2.2 Trial Expiry (Self-Enforcing)

```
Day 1-7:  subscription.status = 'trialing'
          → JWT: { plan: 'premium', trial_plan: 'autopilot', trial_ends_at: X }
          → getEffectivePlan() returns 'autopilot'
          → All features unlocked

Day 8+:   subscription.status = 'active', first payment charged
          → JWT: { plan: 'premium' }  (no trial claims)
          → getEffectivePlan() returns 'premium'
          → Autopilot features locked
          → "Trial expired" banner shown
```

No cron jobs, no manual intervention. The trial is enforced by:
1. Stripe transitioning `trialing` → `active`
2. The next JWT refresh dropping the trial claims
3. `getEffectivePlan()` falling back to the base plan

### 2.3 Autopilot Features Unlocked During Trial

| Feature | GatedFeature Key | Normal Plan |
|---------|-----------------|-------------|
| Kanban Board | `kanban` | Autopilot only |
| AI Orchestration | `autopilot` | Autopilot only |
| Project Website | `project-website` | Autopilot only |
| JSON Export | `json-export` | Autopilot only |

### 2.4 Technical Implementation

| File | Change |
|------|--------|
| `lib/jwt/types.ts` | `trial_plan?: LicensePlan` and `trial_ends_at?: number` on `LicenseClaims` |
| `lib/jwt/sign.ts` | Accepts `trialPlan` and `trialEndsAt` params |
| `app/api/stripe/checkout/route.ts` | `subscription_data.trial_period_days: 7` for Premium |
| `app/api/auth/desktop-token/route.ts` | Queries `subscriptions` for `status=trialing`, injects trial claims |
| `app/api/auth/desktop-refresh/route.ts` | Same trial injection on token refresh |
| `packages/shared/src/auth/feature-gate.ts` | `getEffectivePlan()` and `isInTrial()` functions |
| `apps/electron/src/renderer/atoms/auth-atoms.ts` | `torlyaiEffectivePlanAtom`, `torlyaiIsAutopilotTrialAtom`, `torlyaiTrialEndsAtAtom` |

---

## 3. VIP50 Promo Code Program

### 3.1 Purpose

50 single-use promo codes for **existing torly.ai users** who signed up before the desktop app launched. These give a Premium subscription with:
- 7-day Autopilot trial (from `trial_period_days: 7`)
- First week free (from VIP50 coupon: 100% off, duration: once)
- Total: ~2 weeks free before first £168 charge

### 3.2 Stripe Configuration

| Attribute | Value |
|-----------|-------|
| Coupon ID | `jGyXzGXS` |
| Discount | 100% off |
| Duration | **Once** (first payment only) |
| Max Redemptions | 50 total |
| Metadata | `campaign: vip50-existing-users` |
| Promo Codes | 50 codes with random 4-char suffixes (`VIP50-XXXX`) |

### 3.3 Security: Random Suffixes

Unlike VIP30 (sequential `VIP30-001` to `VIP30-030`), VIP50 uses **random 4-character alphanumeric suffixes** (e.g., `VIP50-K9M2`, `VIP50-T7FX`). This prevents anyone who sees one code from guessing others.

### 3.4 Customer Experience

**Customer sees at checkout:**
```
TorlyAI Premium           £168.00 / week
Promo: VIP50-3B96        -£168.00 (100% off)
───────────────────────────────────────
Due today                  £0.00
7-day free trial, then £168.00/week
```

### 3.5 VIP50 Code Inventory

Full code list stored in `torlyAI/docs/internal/vip50-codes.csv` (gitignored). 50 codes total.

| Code | Status | Assigned To | Date |
|------|--------|-------------|------|
| VIP50-06CB | Assigned | Ranjit Kumar | 2026-03-11 |
| VIP50-0FCB | Assigned | Anshul Dixit | 2026-03-11 |
| VIP50-2A12 | Assigned | Sahufan Kariapper | 2026-03-11 |
| VIP50-2DFB | Assigned | Suyash Gangurde | 2026-03-11 |
| VIP50-2EBD | Assigned | Rohan Thakur | 2026-03-11 |
| VIP50-306C | Assigned | Augusta Okechukwu | 2026-03-11 |
| VIP50-3280 | Assigned | Virbyze Ventures | 2026-03-11 |
| VIP50-3B96 | Assigned | Mayowa | 2026-03-11 |
| VIP50-4217 | Assigned | MD ATAHAR ALI SHEK | 2026-03-11 |
| VIP50-45CA | Assigned | Venkatesh Palathirdhapu | 2026-03-11 |
| VIP50-49E9 | Assigned | Shaffat Shahriar | 2026-03-11 |
| VIP50-5916 | Assigned | Sylvanus | 2026-03-11 |
| VIP50-5BF5 | Assigned | Philip Xavier Diraviam | 2026-03-11 |
| VIP50-5EE4 | Assigned | Emmanuel Shiawoya | 2026-03-11 |
| VIP50-5FBF | Assigned | Peter Opute | 2026-03-11 |
| VIP50-618B | Assigned | Shawn Sequeira | 2026-03-11 |
| VIP50-62AF | Assigned | joan | 2026-03-11 |
| VIP50-CF01 | Assigned | Maf (consultation) | 2026-03-13 |
| VIP50-CF02 | Assigned | Adi Talmor (consultation) | 2026-03-13 |
| VIP50-CF03 | Assigned | Wen Y (consultation) | 2026-03-13 |
| VIP50-CF04 | Assigned | Olayinka Ayodele (consultation) | 2026-03-13 |
| VIP50-687B | Available | — | — |
| VIP50-6E8F | Available | — | — |
| VIP50-726F | Available | — | — |
| VIP50-7272 | Available | — | — |
| VIP50-73C7 | Available | — | — |
| VIP50-7CB3 | Available | — | — |
| VIP50-7D2B | Available | — | — |
| VIP50-7D69 | Available | — | — |
| VIP50-7EB1 | Available | — | — |
| VIP50-8006 | Available | — | — |
| VIP50-839C | Available | — | — |
| VIP50-85B6 | Available | — | — |
| VIP50-8A05 | Available | — | — |
| VIP50-8B9D | Available | — | — |
| VIP50-8E3A | Available | — | — |
| VIP50-921F | Available | — | — |
| VIP50-9286 | Available | — | — |
| VIP50-A075 | Available | — | — |
| VIP50-B635 | Available | — | — |
| VIP50-BABE | Available | — | — |
| VIP50-BBDD | Available | — | — |
| VIP50-BF66 | Available | — | — |
| VIP50-C6EA | Available | — | — |
| VIP50-D3B5 | Available | — | — |
| VIP50-DCBC | Available | — | — |
| VIP50-DECF | Available | — | — |
| VIP50-E38A | Available | — | — |
| VIP50-F173 | Available | — | — |
| VIP50-F265 | Available | — | — |
| VIP50-F735 | Available | — | — |
| VIP50-F7E9 | Available | — | — |
| VIP50-FB22 | Available | — | — |
| VIP50-FC5B | Available | — | — |

> **Update this table** as codes are assigned. Once a code is redeemed, Stripe marks it as used — but this table tracks the *intent* (who was it sent to?).

### 3.6 VIP50 vs VIP30 Comparison

| Attribute | VIP30 | VIP50 |
|-----------|-------|-------|
| Target product | Autopilot (£3,000/quarter) | Premium (£168/week) |
| Code format | Sequential (`VIP30-001`) | Random suffix (`VIP50-3B96`) |
| Discount | 100% off for 1 month | 100% off first payment |
| Autopilot trial | No (full Autopilot access) | Yes (7-day trial included) |
| Total free period | 1 month | ~2 weeks (7-day trial + 1 week coupon) |
| Max codes | 30 | 50 |
| Coupon ID | `t3sYvfRv` | `jGyXzGXS` |

---

## 4. Premium Payment Link

### 4.1 Link Details

| Attribute | Value |
|-----------|-------|
| Payment Link ID | `plink_1T9YMFCVLHA9pfpdYFVblCqg` |
| URL | `https://buy.stripe.com/3cI3cu7pU2zA5v6ez7eQM03` |
| Product | TorlyAI Premium |
| Price | £168.00 GBP / week |
| Trial | 7 days (Stripe-native) |
| Promo Codes | Enabled (VIP50-xxx codes work) |
| After Payment | Redirects to `https://torly.ai/auth/payment-success?tier=premium` |

### 4.2 Why a Payment Link?

The pricing page previously required login before subscribing. For VIP50 invitees (existing torly.ai users who may not be logged in), this adds friction. The Payment Link lets them:

1. Click the link (or "Subscribe to Premium" on `/pricing` when logged out)
2. Pay on Stripe (no torly.ai login needed)
3. Land on `/auth/payment-success` to sign in or create an account
4. Auto-link logic connects their Stripe subscription to their account

### 4.3 Pricing Page Integration

The `/pricing` page now has dual behavior:

| User State | Premium CTA Behavior |
|------------|---------------------|
| **Logged in** | Existing Stripe Checkout flow (`POST /api/stripe/checkout`) |
| **Logged out** | Redirects to Premium Payment Link URL directly |

Configured via `NEXT_PUBLIC_PREMIUM_PAYMENT_LINK_URL` Vercel env var.

### 4.4 Prefilling Email and Promo Code

**Standard link with email prefilled:**
```
https://buy.stripe.com/3cI3cu7pU2zA5v6ez7eQM03?prefilled_email=user@example.com
```

**With VIP50 code pre-applied:**
```
https://buy.stripe.com/3cI3cu7pU2zA5v6ez7eQM03?prefilled_email=user@example.com&prefilled_promo_code=VIP50-3B96
```

**Full price (no promo):**
```
https://buy.stripe.com/3cI3cu7pU2zA5v6ez7eQM03?prefilled_email=user@example.com
```

### 4.5 Premium Payment Link vs Autopilot Payment Link

| Attribute | Premium Link | Autopilot Link |
|-----------|-------------|----------------|
| Link ID | `plink_1T9YMFCVLHA9pfpdYFVblCqg` | `plink_1T80dTCVLHA9pfpd0DcsEFBL` |
| Price | £168/week | £3,000/quarter |
| Trial | 7-day Autopilot trial | None |
| Promo codes | VIP50-xxx | LAUNCH, VIP30-xxx |
| Redirect | `/auth/payment-success?tier=premium` | `/auth/payment-success` |

---

## 5. Sales Workflows

### 5.1 VIP50 Invitation (Existing Users)

For existing torly.ai users who signed up before the desktop app launched:

```
1. Choose an unused VIP50 code from the inventory table (Section 3.5)
2. Update the table: mark as "Assigned" with the customer's name and date
3. Confirm the user's email (they should already have a torly.ai account)
4. Prepare the link:
   https://buy.stripe.com/3cI3cu7pU2zA5v6ez7eQM03
     ?prefilled_email=their@email.com
     &prefilled_promo_code=VIP50-3B96
5. Send with context: "Try TorlyAI Premium free for 2 weeks — includes Autopilot features"
6. Customer clicks → sees £0 due today, 7-day trial + first week free
7. Customer enters card details → webhook provisions automatically
8. They receive 3 emails: Subscription Confirmed + Autopilot Trial Started + (later) Trial Ending
9. Follow up at day 10: "How are you finding TorlyAI?"
```

### 5.2 Standard Premium Sale (No Code)

For new customers who find Premium through the website:

```
1. Customer visits /pricing (logged out)
2. Clicks "Subscribe to Premium" → redirected to Payment Link
3. Enters card details → 7-day free trial, then £168/week
4. Redirected to /auth/payment-success → signs in or creates account
5. Auto-link connects subscription → dashboard shows Premium
6. Desktop app: JWT includes trial_plan='autopilot' for 7 days
7. After 7 days: Autopilot features locked, upgrade banner shown
```

### 5.3 Logged-In Premium Sale

```
1. Customer visits /pricing (logged in)
2. Clicks "Subscribe to Premium" → existing Stripe Checkout flow
3. trial_period_days: 7 included in checkout session
4. Same 7-day Autopilot trial experience
```

### 5.4 Sales Checklist (VIP50)

Before sending any VIP50 invitation:

- [ ] Unused VIP50 code selected from inventory table
- [ ] Inventory table updated (status, name, date)
- [ ] Customer's email confirmed
- [ ] Customer has a torly.ai account (or can create one after payment)
- [ ] Payment Link URL includes `?prefilled_email=` parameter
- [ ] Payment Link URL includes `&prefilled_promo_code=VIP50-XXXX`
- [ ] Customer understands: £0 today → 7-day Autopilot trial → first week free → £168/week

---

## 6. Email Notifications

### 6.1 Email Lifecycle

Seven transactional emails are sent across the user journey via Resend:

| # | Email | Trigger | When |
|---|-------|---------|------|
| 1 | **Welcome** | Profile creation | New signup (email/password or OAuth) |
| 2 | **Subscription Confirmed** | `checkout.session.completed` | Premium or Autopilot checkout completes |
| 3 | **Autopilot Trial Started** | `checkout.session.completed` (status=trialing, tier=premium) | Premium subscription starts with 7-day trial |
| 4 | **Trial Ending Soon** | `customer.subscription.trial_will_end` | ~3 days before trial ends (Stripe sends automatically) |
| 5 | **Trial Ended** | `customer.subscription.updated` (trialing → active) | Trial expires, first charge happens |
| 6 | **Plan Upgraded** | `customer.subscription.updated` (premium → autopilot) | User upgrades to Autopilot |
| 7 | **Payment Failed** | `invoice.payment_failed` | Invoice payment fails |

### 6.2 Email Files

| File | Purpose |
|------|---------|
| `lib/email/send.ts` | Shared Resend client + `sendEmail()` helper |
| `lib/email/templates.ts` | 7 branded HTML email templates |

### 6.3 Email Style

All emails use the TorlyAI brand style (matching the existing Autopilot contact confirmation):
- Amber gradient header bar (4px)
- White card with rounded corners
- TorlyAI logo centered
- Indigo gradient CTA buttons
- Footer: "TorlyAI by Innovatorly.ai · London, United Kingdom"

### 6.4 Webhook Events

The webhook endpoint (`we_1T7xzLCVLHA9pfpd4F28XNvp`) now listens for 7 events:

1. `checkout.session.completed`
2. `customer.subscription.created`
3. `customer.subscription.updated`
4. `customer.subscription.deleted`
5. `customer.subscription.trial_will_end` **(new)**
6. `invoice.payment_succeeded`
7. `invoice.payment_failed`

---

## 7. Desktop App Behavior

### 7.1 Trial Active Banner

When the user has an active Autopilot trial, an amber banner appears below the title bar:

```
┌──────────────────────────────────────────────────────────────┐
│ ⚡ Autopilot trial — 5 days remaining   │ Explore features › │
│   bg-amber-500/5  border-amber-500/20   │ text-amber-500     │
└──────────────────────────────────────────────────────────────┘
```

- Height: 32px (`h-8`), matches existing TrialBanner
- Countdown updates based on `trial_ends_at` from JWT
- Urgency increases (darker amber) when ≤2 days remain

### 7.2 Trial Expired Banner

After the trial ends, a purple banner prompts the user to upgrade:

```
┌──────────────────────────────────────────────────────────────┐
│ 🚀 Your Autopilot trial ended. Keep    │ Upgrade │ Dismiss × │
│    Kanban, AI orchestration & Project   │(primary)│ (ghost)   │
│    Website.                             │         │           │
└──────────────────────────────────────────────────────────────┘
```

- Height: 40px (`h-10`), matches ReadOnlyBanner
- Dismissible (stored in `localStorage` under `torlyai_trial_expired_dismissed`)
- "Upgrade" opens pricing page in external browser

### 7.3 Upgrade Modal

The existing `UpgradeModal` now supports a `trial_expired` trigger type. When the user clicks a locked Autopilot feature after their trial expires, they see:

- Title: "Your Autopilot trial has ended"
- Description: "Your 7-day trial is over. Upgrade to keep Kanban, AI orchestration, Project Website and JSON export."
- Side-by-side Premium (current plan) vs Autopilot (upgrade) cards

### 7.4 Feature Gate Flow

```
JWT decoded → claims.trial_plan = 'autopilot', claims.trial_ends_at = 1773784800
                    ↓
getEffectivePlan(claims) → checks trial_ends_at > now?
                    ↓
  YES → returns 'autopilot' → canAccessFeature('autopilot', 'kanban') → true
  NO  → returns 'premium'   → canAccessFeature('premium', 'kanban') → false
```

### 7.5 Trial State Tracking

The desktop app uses `localStorage` to remember that a trial occurred:

```typescript
// During trial:
localStorage.setItem('torlyai_had_autopilot_trial', 'true')

// After trial:
const showExpiredBanner = !isTrialing && plan === 'premium'
  && localStorage.getItem('torlyai_had_autopilot_trial') === 'true'
```

This is an MVP approach. Future versions may use a JWT claim to track trial history.

---

## 8. User Linking & Webhooks

### 8.1 Payment Link User Resolution

Same 3-step fallback as the Autopilot Payment Link (see [VIP30 Cookbook Section 5.1](vip30-payment-links-cookbook.md#5-user-linking--webhooks)):

```
Step 1: session.metadata.user_id → only set by /api/stripe/checkout (logged-in flow)
Step 2: stripe_customer_id lookup → returning customers
Step 3: customer_email lookup → first-time Payment Link users
Step 4: No match → logs [AUTOPILOT_NO_USER], sales must manually link
```

### 8.2 Post-Payment Signup Flow

```
Payment Link → Stripe checkout → redirect to /auth/payment-success?tier=premium
  → User signs in (Google OAuth or email)
  → auth/callback or create-profile runs linkStripeSubscription()
  → Matches Stripe customer by email → links subscription
  → User redirected to /dashboard with Premium active
```

---

## 9. Tracking & Reporting

### 9.1 Checking VIP50 Code Usage

**Via Stripe CLI:**
```bash
STRIPE_LIVE_KEY=$(security find-generic-password -a torlyai -s STRIPE_SECRET_KEY -w)
stripe promotion_codes list -d "coupon=jGyXzGXS" -d "limit=50" --api-key "$STRIPE_LIVE_KEY" -c
```

Each code's `times_redeemed` field: 0 = available, 1 = used.

**Via Stripe Dashboard:**
1. Navigate to Coupons → `jGyXzGXS` ("VIP50 Premium 7-Day Trial")
2. See redemption count and individual promo codes

### 9.2 Active Trial Users

**Supabase query** — Premium users currently in trial:

```sql
SELECT u.email, u.full_name, s.trial_end, s.status
FROM subscriptions s
JOIN users u ON u.id = s.user_id
WHERE s.tier = 'premium'
  AND s.status = 'trialing'
ORDER BY s.trial_end ASC;
```

### 9.3 Trial Conversion Rate

**Supabase query** — users who upgraded from Premium to Autopilot after a trial:

```sql
SELECT u.email, u.full_name, s.tier, s.created_at
FROM subscriptions s
JOIN users u ON u.id = s.user_id
WHERE s.tier = 'autopilot'
  AND u.id IN (
    SELECT user_id FROM subscriptions WHERE tier = 'premium'
  )
ORDER BY s.created_at DESC;
```

### 9.4 Email Delivery

Check Resend dashboard for delivery status of all transactional emails:
- `https://resend.com/emails` (filter by domain `torly.ai`)

---

## 10. Credential Storage

### 10.1 New Keychain Entries

| Keychain Service Name | What It Stores |
|----------------------|----------------|
| `torlyai-stripe-coupon-vip50` | VIP50 coupon ID (`jGyXzGXS`) |
| `torlyai-stripe-premium-payment-link` | Premium Payment Link ID (`plink_1T9YMFCVLHA9pfpdYFVblCqg`) |

### 10.2 New Vercel Environment Variables

| Variable | Purpose |
|----------|---------|
| `NEXT_PUBLIC_PREMIUM_PAYMENT_LINK_URL` | Premium Payment Link URL (used by pricing page for unauthenticated users) |

### 10.3 Existing Credentials

All other credentials unchanged. See [VIP30 Cookbook Section 7](vip30-payment-links-cookbook.md#7-credential-storage) for the full list.

---

## 11. Troubleshooting

### 11.1 VIP50 code says "invalid"

**Possible causes:**
- Code already redeemed (each code is single-use)
- Coupon's max redemptions (50) reached
- Typo in code (case-sensitive, always uppercase)
- Code entered on wrong Payment Link (VIP50 is for Premium, not Autopilot)

**Check:**
```bash
STRIPE_LIVE_KEY=$(security find-generic-password -a torlyai -s STRIPE_SECRET_KEY -w)
stripe promotion_codes list -d "coupon=jGyXzGXS" -d "limit=50" --api-key "$STRIPE_LIVE_KEY" -c | grep -A2 "VIP50-XXXX"
```

### 11.2 Trial not showing in desktop app

**Diagnosis:**
1. Decode the JWT (`jwt.io`) and check for `trial_plan` and `trial_ends_at` claims
2. If missing: the subscription may not be in `trialing` status

**Possible causes:**
- Subscription already transitioned to `active` (trial over)
- Token hasn't been refreshed since subscribing → trigger re-auth or wait for next refresh
- The `subscriptions` table doesn't have `status=trialing` (check Supabase)

### 11.3 Trial expired but banner doesn't show

The expired banner uses `localStorage`. If the user:
- Cleared browser data → flag `torlyai_had_autopilot_trial` was removed
- Logged in on a new device → flag doesn't exist yet

**Fix:** This is a known MVP limitation. The banner will show on the device where the trial was active.

### 11.4 Emails not being sent

**Check:**
1. `RESEND_API_KEY` set on Vercel? (`vercel env ls` → look for it)
2. `RESEND_FROM_EMAIL` set? Falls back to `TorlyAI <noreply@torly.ai>`
3. Domain `torly.ai` verified in Resend dashboard?
4. Check Vercel runtime logs for `[email]` entries

### 11.5 Customer paid via VIP50 but dashboard shows "free"

Same resolution as VIP30 — see [VIP30 Cookbook Section 9.1](vip30-payment-links-cookbook.md#91-customer-paid-but-dashboard-still-shows-free).

### 11.6 Webhook not receiving `trial_will_end` events

Verify the event is enabled on the webhook endpoint:
```bash
STRIPE_LIVE_KEY=$(security find-generic-password -a torlyai -s STRIPE_SECRET_KEY -w)
stripe webhook_endpoints retrieve we_1T7xzLCVLHA9pfpd4F28XNvp --api-key "$STRIPE_LIVE_KEY" -c
```

Should list `customer.subscription.trial_will_end` in `enabled_events`.

---

## Appendix A: Message Templates

### A.1 VIP50 Invitation Email

```
Subject: Your exclusive TorlyAI Premium trial — 2 weeks free

Hi [Name],

You're one of the first 50 people to try TorlyAI Premium. As a thank you
for being an early member of torly.ai, here's your personal invitation:

[PAYMENT LINK WITH VIP50-XXXX CODE]

What you'll get:
- 7 days of full Autopilot features (Kanban, AI orchestration, Project Website)
- First week of Premium completely free
- All 6 AI agents for your business plan
- Financial modelling, interview prep, and export tools

Total free period: ~2 weeks. After that: £168/week.

Enter your card details to start (you won't be charged today).

Best,
[Sales Name]
TorlyAI Team
```

### A.1b Consultation Follow-up Email (Version C: Personal Note)

*For contacts who booked LinkedIn consultations but the call was missed. Uses `vip50_consultation` email type. Added 2026-03-13.*

```
Subject: A follow-up on your Innovator Visa consultation

[First Name], I owe you a conversation.

I noticed you booked a consultation with TorlyAI about the UK Innovator
Founder Visa — and we didn't get to connect. I'm sorry about that.

I'd still love to help. Instead of rescheduling, I want to offer you
something that might be even more useful: full access to TorlyAI Premium
for 2 weeks, on us.

Think of it as the conversation we should have had — except instead of
30 minutes of advice, you get a team of 6 AI specialists working on your
actual application around the clock.

✓ 7 days of full Autopilot features (Kanban board, AI orchestration, Project Website)
✓ Plus your first week of Premium at no charge
✓ All 6 AI agents: McGonagall, Dumbledore, Harry, Hermione, Kingsley, Dobby

Your personal code: [VIP50-CFxx]

[ Start Your Free Trial — £0 Today ]

You'll need to enter a card, but you won't be charged today. Cancel
anytime before billing starts.

If you'd still prefer a real conversation, just reply — I'm happy to
find a time.

— Jason
Founder, TorlyAI
```

### A.2 Trial Ending Follow-Up (Day 5)

```
Subject: How are you finding TorlyAI?

Hi [Name],

Your Autopilot trial ends in 2 days. How's it going?

If you're enjoying the Kanban board and AI orchestration, they'll continue
automatically with your Premium subscription. If you want to keep them
permanently, upgrade to Autopilot:

https://torly.ai/pricing?plan=autopilot

Use code LAUNCH for £1,998/quarter (33% off).

Questions? Reply to this email.

Best,
[Sales Name]
TorlyAI Team
```

### A.3 Post-Trial Upgrade Nudge (Day 14)

```
Subject: Miss the Kanban board? Upgrade to Autopilot

Hi [Name],

It's been a week since your Autopilot trial ended. If you miss:
- Kanban project management
- AI orchestration (multi-agent automation)
- Project Website for sharing progress

You can get them back with Autopilot: https://torly.ai/pricing?plan=autopilot

Use code LAUNCH for £1,998/quarter (33% off the full price).

Your Premium subscription continues with all 6 AI agents, business plan
generation, financial modelling, and interview prep.

Best,
[Sales Name]
TorlyAI Team
```
