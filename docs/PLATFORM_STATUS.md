# Platform Status

> **Machine-generated. Do not hand-edit.** Produced by `scripts/generate-platform-status.sh`
> from the latest `scripts/validate-golden-path-*.sh` reports. Regenerated nightly and
> on-demand by `.github/workflows/golden-path-verification.yml`.
>
> Last run: 2026-12-29T04:38:16Z — [workflow run](https://github.com/uFawkes/fawkes/actions/runs/52450169283)

| Plane | Status | Passed / Total | Last Checked |
|---|---|---|---|
| devex (java-fawkes-path) | 🟡 partial | 3/5 | 2026-12-29T04:36:58Z |
| devex (nodejs-fawkes-path) | 🟡 partial | 3/5 | 2026-12-29T04:35:09Z |
| devex (python-fawkes-path) | 🟡 partial | 3/5 | 2026-12-29T04:35:58Z |
| dora | 🔴 all failed | 0/2 | 2026-12-29T04:36:36Z |
| gitops (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-29T04:37:01Z |
| gitops (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-29T04:35:12Z |
| gitops (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-29T04:36:01Z |
| observability (java-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-29T04:37:16Z |
| observability (nodejs-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-29T04:35:26Z |
| observability (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-29T04:36:14Z |
| pipeline (java-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-29T04:37:19Z |
| pipeline (nodejs-fawkes-path) | 🟡 partial | 1/2 | 2026-12-29T04:35:28Z |
| pipeline (python-fawkes-path) | 🟢 all passed | 9/9 | 2026-12-29T04:36:17Z |
| progressive-delivery | 🟢 all passed | 7/7 | 2026-12-29T04:36:37Z |
| resources (java-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-29T04:37:21Z |
| resources (nodejs-fawkes-path) | 🟢 all passed | 5/5 | 2026-12-29T04:35:30Z |
| resources (python-fawkes-path) | 🟢 all passed | 7/7 | 2026-12-29T04:36:21Z |
| security (java-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-29T04:37:27Z |
| security (nodejs-fawkes-path) | 🟢 all passed | 4/4 | 2026-12-29T04:35:37Z |
| security (python-fawkes-path) | 🟢 all passed | 8/8 | 2026-12-29T04:36:29Z |

## Nightly suites

One row per suite and environment, from each suite's newest `reports/suite-<suite>-<environment>-*.json`
(#3417). A suite with no report shows no data, never green. The last column marks the last 7 nights,
oldest first (🟢 passed, 🔴 failed or tested nothing, ⚪ no run); the weekly acceptance suite gets one mark.

| Suite | Environment | Result | Passed | Failed | Skipped | Run | Finished | Last 7 nights |
|---|---|---|---|---|---|---|---|---|
| golden-path-verification | staging | 🔴 failed | 116 | 3 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52449779209) | 2026-12-29T04:37:49Z | 🟢🟢🟢🟢🔴🔴🔴 |
| aks-smoke | staging | 🔴 failed | 30 | 2 | 7 | [run](https://github.com/uFawkes/fawkes/actions/runs/52267356224) | 2026-12-28T09:35:44Z | 🟢🔴🟢⚪🔴🔴⚪ |
| release-gate-lan | dev | 🟢 passed | 45 | 0 | 4 | [run](https://github.com/uFawkes/fawkes/actions/runs/52449488822) | 2026-12-29T04:33:20Z | 🟢🟢🔴⚪🔴🔴🟢 |
| lan-smoke-report | dev | 🔴 failed | 109 | 3 | 18 | [run](https://github.com/uFawkes/fawkes/actions/runs/52213607632) | 2026-12-28T03:01:13Z | 🟢🟢🔴⚪🔴🔴⚪ |
| golden-path-acceptance | staging | 🔴 failed | 19 | 3 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52236563533) | 2026-12-28T06:06:11Z | 🔴 week of 2026-12-28 |
| member-journeys | — | ⚪ no data | | | | | never | |
| recovery-checks | k3s-lan | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52216001830) | 2026-12-28T03:24:13Z | ⚪⚪⚪⚪🟢🟢⚪ |
| recovery-checks | staging | 🟢 passed | 2 | 0 | 0 | [run](https://github.com/uFawkes/fawkes/actions/runs/52216001830) | 2026-12-28T03:21:38Z | ⚪⚪⚪⚪🟢🟢⚪ |

## What this replaces

Prior to this, `docs/BACKLOG.md`'s per-phase status tables were hand-typed and
drifted from reality in both directions (see the Phase 2 audit this file's
generation was born from). This page is the single source of truth for
"is it actually working right now" - `BACKLOG.md` should link here, not
duplicate a status claim.
