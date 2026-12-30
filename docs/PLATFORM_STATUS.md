# Platform Status

> **Machine-generated. Do not hand-edit.** Produced by `scripts/generate-platform-status.sh`
> from the latest `scripts/validate-golden-path-*.sh` reports. Regenerated nightly and
> on-demand by `.github/workflows/golden-path-verification.yml`.
>
> Last run: 2026-12-30T03:21:27Z — [workflow run](https://github.com/uFawkes/fawkes/actions/runs/52670217155)

| Plane | Status | Passed / Total | Last Checked |
|---|---|---|---|
| devex (java-fawkes-path) | 🟡 partial | 3/5 | 2026-12-30T03:18:34Z |
| devex (nodejs-fawkes-path) | 🟡 partial | 3/5 | 2026-12-30T03:19:24Z |
| devex (python-fawkes-path) | 🟡 partial | 3/5 | 2026-12-30T03:20:09Z |
| dora | 🔴 all failed | 0/2 | 2026-12-30T03:20:43Z |
| gitops (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T03:18:37Z |
| gitops (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T03:19:27Z |
| gitops (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T03:20:11Z |
| observability (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T03:18:49Z |
| observability (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T03:19:39Z |
| observability (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T03:20:24Z |
| pipeline (java-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-30T03:18:52Z |
| pipeline (nodejs-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-30T03:19:42Z |
| pipeline (python-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-30T03:20:28Z |
| progressive-delivery | 🟢 all passed | 7/7 | 2026-12-30T03:20:44Z |
| resources (java-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-30T03:18:54Z |
| resources (nodejs-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-30T03:19:44Z |
| resources (python-fawkes-path) | 🟢 all passed | 7/7 | 2026-12-30T03:20:31Z |
| security (java-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-30T03:19:01Z |
| security (nodejs-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-30T03:19:47Z |
| security (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-30T03:20:37Z |

## Nightly suites

One row per suite and environment, from each suite's newest `reports/suite-<suite>-<environment>-*.json`
(#3417). A suite with no report shows no data, never green. The last column marks the last 7 nights,
oldest first (🟢 passed, 🔴 failed or tested nothing, ⚪ no run); the weekly acceptance suite gets one mark.

| Suite | Environment | Result | Passed | Failed | Skipped | Run | Finished | Last 7 nights |
|---|---|---|---|---|---|---|---|---|
| golden-path-verification | staging | 🔴 failed | 124 | 2 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52669824412) | 2026-12-30T03:21:02Z | 🟢🟢🟢🔴🔴🔴🔴 |
| aks-smoke | staging | 🔴 failed | 30 | 2 | 7 | [run](https://github.com/uFawkes/fawkes/actions/runs/52450419431) | 2026-12-29T04:40:39Z | 🔴🟢⚪🔴🔴🔴⚪ |
| release-gate-lan | dev | 🟢 passed | 45 | 0 | 4 | [run](https://github.com/uFawkes/fawkes/actions/runs/52669176465) | 2026-12-30T03:14:09Z | 🟢🔴⚪🔴🔴🟢🟢 |
| lan-smoke-report | dev | 🟢 passed | 112 | 0 | 18 | [run](https://github.com/uFawkes/fawkes/actions/runs/52451322746) | 2026-12-29T04:47:37Z | 🟢🔴⚪🔴🔴🟢⚪ |
| golden-path-acceptance | staging | 🔴 failed | 19 | 3 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52236563533) | 2026-12-28T06:06:11Z | 🔴 week of 2026-12-28 |
| member-journeys | — | ⚪ no data | | | | | never | |
| recovery-checks | k3s-lan | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52452716353) | 2026-12-29T05:06:24Z | ⚪⚪⚪🟢🟢🟢⚪ |
| recovery-checks | staging | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52452716353) | 2026-12-29T05:03:47Z | ⚪⚪⚪🟢🟢🟢⚪ |

## What this replaces

Prior to this, `docs/BACKLOG.md`'s per-phase status tables were hand-typed and
drifted from reality in both directions (see the Phase 2 audit this file's
generation was born from). This page is the single source of truth for
"is it actually working right now" - `BACKLOG.md` should link here, not
duplicate a status claim.
