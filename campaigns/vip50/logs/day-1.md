---
campaign: vip50
type: daily-report
day: 1
date: 2026-03-13
status: active
pattern: B2C
---

# Day 1 — Stage 1 — 24h Monitoring Report

**Date:** 2026-03-13
**Campaign Day:** 1
**Report Type:** monitoring

## Metrics

| Metric | Value | Notes |
|--------|-------|-------|
| Emails Sent | 21 (17 VIP + 4 consultation) | All successful |
| Delivered | 21/21 (100%) | All delivered, 0 bounces |
| Opened | 0 (0%) | No opens tracked yet |
| Clicked | 0 (0%) | No clicks tracked yet |
| Bounced | 0 | Clean list |
| Codes Redeemed | 1 (Mayowa) | Redeemed without tracking an open/click |
| Paid | 0 | No conversions yet from VIP50 |

## Observations

1. Delivery is solid — 100% delivered, 0 bounces. The email list is clean.
2. Opens/clicks at 0% — likely a tracking pixel issue. Resend uses tracking pixels for opens and link wrapping for clicks. Possible causes: email clients blocking tracking pixels (Gmail, Apple Mail privacy), Resend open tracking may not be enabled on the account, or users may genuinely not have opened yet.
3. Mayowa redeemed their code without a tracked open/click — they may have gone directly to the Stripe link or had tracking blocked.
4. All Resend webhook events are email.delivered only — zero email.opened or email.clicked events have been fired by Resend.

## Action Items

- [ ] Check if Resend open/click tracking is enabled in Resend settings (may need to be toggled on separately from webhooks)
- [ ] Vercel Hobby plan logs only show 30 min retention — cannot verify 9 AM UTC cron execution. Cron config is correct (0 9 * * *) and enabled. Today it would have been a no-op (all Stage 1 already sent).
