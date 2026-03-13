---
campaign: {{slug}}
type: campaign-plan
date: {{date}}
status: draft
pattern: {{B2C|B2B}}
owner: Jason
---

# {{Campaign Name}} — Campaign Plan

**Slug:** {{slug}}
**Type:** {{B2C/B2B}}
**Status:** Draft
**Owner:** Jason
**Created:** {{date}}
**Campaign Period:** {{start}} — {{end}}

## 1. Objectives

| # | Objective | Target | How to Measure |
|---|-----------|--------|----------------|
| 1 | ... | ... | ... |

## 2. Target Audience

- **Size:** {{N}} users/firms
- **Source:** {{where the list comes from}}
- **Segmentation:** {{how they're grouped}}

| Segment | Size | Description |
|---------|------|-------------|
| ... | ... | ... |

## 3. Email Sequence

| Stage | Day | Email Type | Subject Line | Send To |
|-------|-----|-----------|--------------|---------|
| 1 | 0 | {{slug}}_intro | ... | All |
| 2 | 3 | {{slug}}_followup | ... | Non-converters |

## 4. Funnel Stages

Sent → Delivered → Opened → Clicked → {{conversion_action}} → {{end_goal}}

## 5. Offer Strategy

{{Promo codes, discounts, or N/A}}

## 6. Success Metrics

| Metric | Target | Stretch |
|--------|--------|---------|
| ... | ... | ... |

## 7. Infrastructure Requirements

- [ ] Email types to register in `lib/email/tracking.ts`
- [ ] Templates to add in `lib/email/templates.ts`
- [ ] Campaign to register in `/api/admin/campaigns/[slug]/route.ts`
- [ ] Dashboard component to create
- [ ] Cron configuration (if automated sends)
- [ ] Stripe promo codes (if applicable)

## 8. Execution Timeline

### Pre-Launch
- [ ] ...

### Day 0 — Launch
- [ ] ...

### Day {{N}} — Follow-up
- [ ] ...

### Day {{end}} — Wrap
- [ ] ...

## 9. Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| ... | ... | ... |
