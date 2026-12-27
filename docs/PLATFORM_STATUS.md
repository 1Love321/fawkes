# Platform Status

> **Machine-generated. Do not hand-edit.** Produced by `scripts/generate-platform-status.sh`
> from the latest `scripts/validate-golden-path-*.sh` reports. Regenerated nightly and
> on-demand by `.github/workflows/golden-path-verification.yml`.
>
> Last run: 2026-12-27T11:23:18Z — [workflow run](https://github.com/uFawkes/fawkes/actions/runs/52101088839)

| Plane | Status | Passed / Total | Last Checked |
|---|---|---|---|
| devex (java-fawkes-path) | 🟡 partial | 3/5 | 2026-12-27T02:21:38Z |
| devex (nodejs-fawkes-path) | 🟡 partial | 3/5 | 2026-12-27T02:20:47Z |
| devex (python-fawkes-path) | 🟡 partial | 3/5 | 2026-12-27T02:22:26Z |
| dora | 🔴 all failed | 0/2 | 2026-12-27T02:23:00Z |
| gitops (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-27T02:21:40Z |
| gitops (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-27T02:20:50Z |
| gitops (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-27T02:22:28Z |
| observability (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-27T02:21:54Z |
| observability (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-27T02:21:04Z |
| observability (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-27T02:22:42Z |
| pipeline (java-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-27T02:21:57Z |
| pipeline (nodejs-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-27T02:21:07Z |
| pipeline (python-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-27T02:22:46Z |
| progressive-delivery | 🟢 all passed | 7/7 | 2026-12-27T02:23:00Z |
| resources (java-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-27T02:21:59Z |
| resources (nodejs-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-27T02:21:09Z |
| resources (python-fawkes-path) | 🟢 all passed | 7/7 | 2026-12-27T02:22:49Z |
| security (java-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-27T02:22:04Z |
| security (nodejs-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-27T02:21:16Z |
| security (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-27T02:22:57Z |

## Nightly suites

One row per suite and environment, from each suite's newest `reports/suite-<suite>-<environment>-*.json`
(#3417). A suite with no report shows no data, never green. The last column marks the last 7 nights,
oldest first (🟢 passed, 🔴 failed or tested nothing, ⚪ no run); the weekly acceptance suite gets one mark.

| Suite | Environment | Result | Passed | Failed | Skipped | Run | Finished | Last 7 nights |
|---|---|---|---|---|---|---|---|---|
| golden-path-verification | staging | 🔴 failed | 124 | 2 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52043629158) | 2026-12-27T02:23:18Z | 🟢🟢🟢🟢🟢🟢🔴 |
| aks-smoke | staging | 🔴 failed | 30 | 2 | 7 | [run](https://github.com/uFawkes/fawkes/actions/runs/52100930858) | 2026-12-27T11:22:18Z | 🔴🟢🟢🔴🟢⚪🔴 |
| release-gate-lan | dev | 🔴 failed | 43 | 2 | 4 | [run](https://github.com/uFawkes/fawkes/actions/runs/52042767749) | 2026-12-27T02:13:12Z | ⚪🟢🟢🟢🔴⚪🔴 |
| lan-smoke-report | dev | 🔴 failed | 109 | 3 | 18 | [run](https://github.com/uFawkes/fawkes/actions/runs/52045853416) | 2026-12-27T02:42:11Z | ⚪🔴🟢🟢🔴⚪🔴 |
| golden-path-acceptance | staging | 🟢 passed | 27 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/51058301197) | 2026-12-22T12:36:20Z | 🟢 week of 2026-12-22 |
| member-journeys | — | ⚪ no data | | | | | never | |
| recovery-checks | k3s-lan | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52046903480) | 2026-12-27T02:59:44Z | ⚪⚪⚪⚪⚪⚪🟢 |
| recovery-checks | staging | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52046903480) | 2026-12-27T02:56:20Z | ⚪⚪⚪⚪⚪⚪🟢 |

## What this replaces

Prior to this, `docs/BACKLOG.md`'s per-phase status tables were hand-typed and
drifted from reality in both directions (see the Phase 2 audit this file's
generation was born from). This page is the single source of truth for
"is it actually working right now" - `BACKLOG.md` should link here, not
duplicate a status claim.
