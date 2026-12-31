# Platform Status

> **Machine-generated. Do not hand-edit.** Produced by `scripts/generate-platform-status.sh`
> from the latest `scripts/validate-golden-path-*.sh` reports. Regenerated nightly and
> on-demand by `.github/workflows/golden-path-verification.yml`.
>
> Last run: 2026-12-31T03:23:23Z — [workflow run](https://github.com/uFawkes/fawkes/actions/runs/52893409737)

| Plane | Status | Passed / Total | Last Checked |
|---|---|---|---|
| devex (java-fawkes-path) | 🟡 partial | 3/5 | 2026-12-30T09:40:08Z |
| devex (nodejs-fawkes-path) | 🟡 partial | 3/5 | 2026-12-30T09:39:25Z |
| devex (python-fawkes-path) | 🟡 partial | 3/5 | 2026-12-30T09:40:52Z |
| dora | 🟢 all passed | 2/2 | 2026-12-30T09:41:19Z |
| gitops (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:40:11Z |
| gitops (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:39:28Z |
| gitops (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:40:55Z |
| observability (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:40:21Z |
| observability (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:39:38Z |
| observability (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:41:06Z |
| pipeline (java-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-30T09:40:25Z |
| pipeline (nodejs-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-30T09:39:41Z |
| pipeline (python-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-30T09:41:09Z |
| progressive-delivery | 🟢 all passed | 7/7 | 2026-12-30T09:41:20Z |
| resources (java-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-30T09:40:27Z |
| resources (nodejs-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-30T09:39:43Z |
| resources (python-fawkes-path) | 🟢 all passed | 7/7 | 2026-12-30T09:41:13Z |
| security (java-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-30T09:40:32Z |
| security (nodejs-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-30T09:39:46Z |
| security (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:41:18Z |

## Nightly suites

One row per suite and environment, from each suite's newest `reports/suite-<suite>-<environment>-*.json`
(#3417). A suite with no report shows no data, never green. The last column marks the last 7 nights,
oldest first (🟢 passed, 🔴 failed or tested nothing, ⚪ no run); the weekly acceptance suite gets one mark.

| Suite | Environment | Result | Passed | Failed | Skipped | Run | Finished | Last 7 nights |
|---|---|---|---|---|---|---|---|---|
| golden-path-verification | staging | 🟢 passed | 126 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52722542628) | 2026-12-30T09:41:37Z | 🟢🟢🔴🔴🔴🟢⚪ |
| aks-smoke | staging | 🟢 passed | 32 | 0 | 7 | [run](https://github.com/uFawkes/fawkes/actions/runs/52671806806) | 2026-12-30T03:33:29Z | 🟢⚪🔴🔴🔴🟢⚪ |
| release-gate-lan | dev | 🔴 tested nothing | 0 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52893335568) | 2026-12-31T03:22:57Z | 🔴⚪🔴🔴🟢🟢🔴 |
| lan-smoke-report | dev | 🟢 passed | 112 | 0 | 18 | [run](https://github.com/uFawkes/fawkes/actions/runs/52672284244) | 2026-12-30T03:36:55Z | 🔴⚪🔴🔴🟢🟢⚪ |
| golden-path-acceptance | staging | 🔴 failed | 19 | 3 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52236563533) | 2026-12-28T06:06:11Z | 🔴 week of 2026-12-28 |
| member-journeys | — | ⚪ no data | | | | | never | |
| recovery-checks | k3s-lan | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52673301868) | 2026-12-30T03:46:50Z | ⚪⚪🟢🟢🟢🟢⚪ |
| recovery-checks | staging | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52673301868) | 2026-12-30T03:52:48Z | ⚪⚪🟢🟢🟢🟢⚪ |

## What this replaces

Prior to this, `docs/BACKLOG.md`'s per-phase status tables were hand-typed and
drifted from reality in both directions (see the Phase 2 audit this file's
generation was born from). This page is the single source of truth for
"is it actually working right now" - `BACKLOG.md` should link here, not
duplicate a status claim.
