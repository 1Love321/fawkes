# Platform Status

> **Machine-generated. Do not hand-edit.** Produced by `scripts/generate-platform-status.sh`
> from the latest `scripts/validate-golden-path-*.sh` reports. Regenerated nightly and
> on-demand by `.github/workflows/golden-path-verification.yml`.
>
> Last run: 2026-12-30T09:38:20Z — [workflow run](https://github.com/uFawkes/fawkes/actions/runs/52722799312)

| Plane | Status | Passed / Total | Last Checked |
|---|---|---|---|
| devex (java-fawkes-path) | 🟡 partial | 3/5 | 2026-12-30T09:35:03Z |
| devex (nodejs-fawkes-path) | 🟡 partial | 3/5 | 2026-12-30T09:35:47Z |
| devex (python-fawkes-path) | 🟡 partial | 3/5 | 2026-12-30T09:36:29Z |
| dora | 🟢 all passed | 2/2 | 2026-12-30T09:36:57Z |
| gitops (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:35:06Z |
| gitops (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:35:50Z |
| gitops (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:36:32Z |
| observability (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:35:17Z |
| observability (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:36:01Z |
| observability (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:36:43Z |
| pipeline (java-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-30T09:35:20Z |
| pipeline (nodejs-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-30T09:36:04Z |
| pipeline (python-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-30T09:36:46Z |
| progressive-delivery | 🟢 all passed | 7/7 | 2026-12-30T09:36:57Z |
| resources (java-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-30T09:35:22Z |
| resources (nodejs-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-30T09:36:06Z |
| resources (python-fawkes-path) | 🟢 all passed | 7/7 | 2026-12-30T09:36:50Z |
| security (java-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-30T09:35:27Z |
| security (nodejs-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-30T09:36:09Z |
| security (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T09:36:56Z |

## Nightly suites

One row per suite and environment, from each suite's newest `reports/suite-<suite>-<environment>-*.json`
(#3417). A suite with no report shows no data, never green. The last column marks the last 7 nights,
oldest first (🟢 passed, 🔴 failed or tested nothing, ⚪ no run); the weekly acceptance suite gets one mark.

| Suite | Environment | Result | Passed | Failed | Skipped | Run | Finished | Last 7 nights |
|---|---|---|---|---|---|---|---|---|
| golden-path-verification | staging | 🟢 passed | 126 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52722329970) | 2026-12-30T09:37:31Z | 🟢🟢🟢🔴🔴🔴🟢 |
| aks-smoke | staging | 🟢 passed | 32 | 0 | 7 | [run](https://github.com/uFawkes/fawkes/actions/runs/52671806806) | 2026-12-30T03:33:29Z | 🔴🟢⚪🔴🔴🔴🟢 |
| release-gate-lan | dev | 🟢 passed | 45 | 0 | 4 | [run](https://github.com/uFawkes/fawkes/actions/runs/52669176465) | 2026-12-30T03:14:09Z | 🟢🔴⚪🔴🔴🟢🟢 |
| lan-smoke-report | dev | 🟢 passed | 112 | 0 | 18 | [run](https://github.com/uFawkes/fawkes/actions/runs/52672284244) | 2026-12-30T03:36:55Z | 🟢🔴⚪🔴🔴🟢🟢 |
| golden-path-acceptance | staging | 🔴 failed | 19 | 3 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52236563533) | 2026-12-28T06:06:11Z | 🔴 week of 2026-12-28 |
| member-journeys | — | ⚪ no data | | | | | never | |
| recovery-checks | k3s-lan | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52673301868) | 2026-12-30T03:46:50Z | ⚪⚪⚪🟢🟢🟢🟢 |
| recovery-checks | staging | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52673301868) | 2026-12-30T03:52:48Z | ⚪⚪⚪🟢🟢🟢🟢 |

## What this replaces

Prior to this, `docs/BACKLOG.md`'s per-phase status tables were hand-typed and
drifted from reality in both directions (see the Phase 2 audit this file's
generation was born from). This page is the single source of truth for
"is it actually working right now" - `BACKLOG.md` should link here, not
duplicate a status claim.
