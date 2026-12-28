# Platform Status

> **Machine-generated. Do not hand-edit.** Produced by `scripts/generate-platform-status.sh`
> from the latest `scripts/validate-golden-path-*.sh` reports. Regenerated nightly and
> on-demand by `.github/workflows/golden-path-verification.yml`.
>
> Last run: 2026-12-28T03:24:35Z — [workflow run](https://github.com/uFawkes/fawkes/actions/runs/52216604647)

| Plane | Status | Passed / Total | Last Checked |
|---|---|---|---|
| devex (java-fawkes-path) | 🟡 partial | 3/5 | 2026-12-28T02:44:01Z |
| devex (nodejs-fawkes-path) | 🟡 partial | 3/5 | 2026-12-28T02:42:58Z |
| devex (python-fawkes-path) | 🟡 partial | 3/5 | 2026-12-28T02:45:54Z |
| dora | 🔴 all failed | 0/2 | 2026-12-28T02:46:40Z |
| gitops (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-28T02:44:03Z |
| gitops (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-28T02:43:01Z |
| gitops (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-28T02:45:57Z |
| observability (java-fawkes-path) | 🟡 partial | 2/3 | 2026-12-28T02:44:30Z |
| observability (nodejs-fawkes-path) | 🟡 partial | 2/3 | 2026-12-28T02:43:28Z |
| observability (python-fawkes-path) | 🟡 partial | 2/3 | 2026-12-28T02:46:24Z |
| pipeline (java-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-28T02:44:54Z |
| pipeline (nodejs-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-28T02:43:31Z |
| pipeline (python-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-28T02:46:27Z |
| progressive-delivery | 🟢 all passed | 7/7 | 2026-12-28T02:46:41Z |
| resources (java-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-28T02:45:15Z |
| resources (nodejs-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-28T02:43:33Z |
| resources (python-fawkes-path) | 🟢 all passed | 7/7 | 2026-12-28T02:46:31Z |
| security (java-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-28T02:45:33Z |
| security (nodejs-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-28T02:43:40Z |
| security (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-28T02:46:39Z |

## Nightly suites

One row per suite and environment, from each suite's newest `reports/suite-<suite>-<environment>-*.json`
(#3417). A suite with no report shows no data, never green. The last column marks the last 7 nights,
oldest first (🟢 passed, 🔴 failed or tested nothing, ⚪ no run); the weekly acceptance suite gets one mark.

| Suite | Environment | Result | Passed | Failed | Skipped | Run | Finished | Last 7 nights |
|---|---|---|---|---|---|---|---|---|
| golden-path-verification | staging | 🔴 failed | 106 | 5 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52211480510) | 2026-12-28T02:47:00Z | 🟢🟢🟢🟢🟢🔴🔴 |
| aks-smoke | staging | 🔴 failed | 29 | 3 | 7 | [run](https://github.com/uFawkes/fawkes/actions/runs/52212677574) | 2026-12-28T02:53:14Z | 🟢🟢🔴🟢⚪🔴🔴 |
| release-gate-lan | dev | 🔴 failed | 43 | 2 | 4 | [run](https://github.com/uFawkes/fawkes/actions/runs/52210871156) | 2026-12-28T02:38:12Z | 🟢🟢🟢🔴⚪🔴🔴 |
| lan-smoke-report | dev | 🔴 failed | 109 | 3 | 18 | [run](https://github.com/uFawkes/fawkes/actions/runs/52213607632) | 2026-12-28T03:01:13Z | 🔴🟢🟢🔴⚪🔴🔴 |
| golden-path-acceptance | staging | 🟢 passed | 27 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/51058301197) | 2026-12-22T12:36:20Z | 🟢 week of 2026-12-22 |
| member-journeys | — | ⚪ no data | | | | | never | |
| recovery-checks | k3s-lan | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52216001830) | 2026-12-28T03:24:13Z | ⚪⚪⚪⚪⚪🟢🟢 |
| recovery-checks | staging | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52216001830) | 2026-12-28T03:21:38Z | ⚪⚪⚪⚪⚪🟢🟢 |

## What this replaces

Prior to this, `docs/BACKLOG.md`'s per-phase status tables were hand-typed and
drifted from reality in both directions (see the Phase 2 audit this file's
generation was born from). This page is the single source of truth for
"is it actually working right now" - `BACKLOG.md` should link here, not
duplicate a status claim.
