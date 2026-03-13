---
campaign: vip50
type: campaign-plan
date: 2026-03-11
status: active
pattern: B2C
owner: Jason
---

# VIP50 Premium Trial Launch — Email Campaign Plan

**Date:** 2026-03-11
**Status:** Active (Day 1)
**Last Updated:** 2026-03-13

## Overview
Campaign to invite 21 users to try TorlyAI Premium Desktop app with 2 weeks free via VIP50 promo codes.

## Target Audience
- **Priority 1 — VIP (engaged):** 10 users who ran 1+ assessments on torly.ai
- **Priority 2 — VIP (dormant):** 7 registered but never assessed
- **Consultation follow-ups:** 4 users who booked LinkedIn consultations but missed the call (added 2026-03-13)
- **Total:** 21 users

## Email Sequence
- **Day 0 (Mar 12):** Invitation email to all 17 VIP users + consultation template (Version C) to 4 consultation users (Mar 13)
- **Day 3 (Mar 15):** Follow-up to non-redeemers
- **Day 7 (Mar 19):** Last chance to non-redeemers
- **Soft deadline:** March 25, 2026

## Consultation Follow-ups (Added 2026-03-13)
4 contacts who booked free consultations via LinkedIn but the call was missed. They receive a personalised "Version C" email template — a personal apology + same VIP50 trial offer. Uses `vip50_consultation` email type (alias of `vip50_invitation` for dedup).

| # | Name | Email | Code | Stripe Promo ID |
|---|------|-------|------|-----------------|
| 18 | Maf | mayouf@gmail.com | VIP50-CF01 | promo_1TAVd7CVLHA9pfpd5GyXFaPK |
| 19 | Adi Talmor | aditalmor2@gmail.com | VIP50-CF02 | promo_1TAVd8CVLHA9pfpdOeLC7NwF |
| 20 | Wen Y | au4xj3@gmail.com | VIP50-CF03 | promo_1TAVd8CVLHA9pfpdetxZk06x |
| 21 | Olayinka Ayodele | ylinkslope5900@yahoo.com | VIP50-CF04 | promo_1TAVd8CVLHA9pfpdD1k2MY1H |

## Campaign Log

### Day 1 — 2026-03-13 (24h Monitoring)
- **Sent:** 21/21 (17 VIP + 4 consultation). All successful, 0 bounces.
- **Delivered:** 21/21 (100%)
- **Opened:** 0 (0%) — Resend open tracking not firing (only `email.delivered` webhooks received, zero `email.opened`/`email.clicked`)
- **Redeemed:** 1 (Mayowa — redeemed without tracked open/click)
- **Action:** Investigate Resend open/click tracking settings
- **Infrastructure:** Deployed consultation users to ops dashboard, added Campaign Log section to detail page

## Related Documents
- Operations Dashboard: `docs/planning/vip50-operations-dashboard.md`
- Email Content: `docs/planning/vip50-email-content.md`
- VIP50 Cookbook: `docs/cookbooks/vip50-premium-trial-cookbook.md`

## Implementation Streams
1. **Tracking Infrastructure** (torlyAI website repo) — Plausible, UTM, download tracking, payment tracking, webhook logging
2. **Operations Dashboard** (this repo) — Living campaign tracker with Campaign Log
3. **Email Content** (this repo) — Personalized email templates with Stripe links (3 VIP templates + 1 consultation template)
4. **Automated Cron** — `vercel.json` cron at `0 9 * * *` triggers `/api/cron/campaign-send` daily
