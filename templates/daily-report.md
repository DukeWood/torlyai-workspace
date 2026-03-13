---
campaign: {{slug}}
type: daily-report
day: {{N}}
date: {{date}}
status: active
pattern: {{B2C|B2B}}
---

# Day {{N}} — {{Campaign Name}} Monitoring Report

**Date:** {{date}}
**Campaign Day:** {{N}} of {{total_days}}
**Report Type:** monitoring

## Metrics

| Metric | Target | Current | vs Yesterday | Status |
|--------|--------|---------|--------------|--------|
| Emails Sent | {{target}} | {{actual}} | {{delta}} | {{status}} |
| Delivery Rate | >95% | {{actual}}% | — | {{status}} |
| Open Rate | >{{target}}% | {{actual}}% | {{delta}} | {{status}} |
| Click Rate | >{{target}}% | {{actual}}% | {{delta}} | {{status}} |
| Conversions | {{target}} | {{actual}} | {{delta}} | {{status}} |

## Funnel Snapshot

Sent ({{n}}) → Opened ({{n}}) → Clicked ({{n}}) → Converted ({{n}})
  {{rate}}%       {{rate}}%         {{rate}}%          {{rate}}%

## Key Observations

1. {{Most important finding}}
2. {{Second finding}}
3. {{Third finding}}

## Users/Firms Needing Attention

| Name | Current Stage | Action Suggested |
|------|--------------|-----------------|
| {{name}} | {{stage}} | {{action}} |

## Action Items

- [ ] {{Highest priority action}}
- [ ] {{Second action}}

## Suggestions

- {{Improvement idea based on data}}
