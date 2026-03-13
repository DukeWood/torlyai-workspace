# 001 — Desktop Build v2.6.3: Premium Autopilot Trial Features

| Field | Value |
|-------|-------|
| **ID** | 001 |
| **Priority** | Medium |
| **Status** | Pending |
| **Created** | 2026-03-10 |
| **Blocked by** | Nothing (server-side trial works immediately) |

## Summary

Rebuild and publish macOS + Windows desktop installers to ship the Premium Autopilot Trial UI changes. Without this build, desktop users won't see trial banners or the updated feature gating — though the trial itself works server-side via JWT claims.

## What Changed (code requiring new build)

### Feature Gate & Auth Atoms
- `packages/shared/src/auth/torlyai-license-types.ts` — `trial_plan`, `trial_ends_at` claims
- `packages/shared/src/auth/feature-gate.ts` — `getEffectivePlan()`, `isInTrial()`
- `apps/electron/src/renderer/atoms/auth-atoms.ts` — `torlyaiEffectivePlanAtom`, `torlyaiIsAutopilotTrialAtom`, `torlyaiTrialEndsAtAtom`, updated `torlyaiFeatureAccessAtom`

### Desktop UI Components
- `apps/electron/src/renderer/components/auth/AutopilotTrialBanner.tsx` — Amber countdown banner during active trial
- `apps/electron/src/renderer/components/auth/TrialExpiredBanner.tsx` — Purple upgrade CTA after trial expires
- `apps/electron/src/renderer/components/auth/UpgradeModal.tsx` — Added `trial_expired` trigger type
- `apps/electron/src/renderer/App.tsx` — Banner integration, localStorage trial tracking

## Pre-Build Checklist

1. Bump version in `apps/electron/package.json` to `2.6.3`
2. Update `apps/electron/electron-builder.yml` if needed
3. Add changelog entry
4. Run `bun run typecheck:all` — confirm no new errors
5. Run `bun test` — confirm all pass

## Build Commands

```bash
# macOS (arm64 + x64 DMGs)
/release-macos-2-pack

# Windows (x64 + arm64 NSIS installers)
/release-windows-3-pack
```

## Post-Build

1. Verify all packs uploaded to `torlyai/desktop` GitHub Releases
2. Update download links in README and website
3. Run `/release-notes` to generate and publish release notes
4. Mark this backlog item as **Done**
