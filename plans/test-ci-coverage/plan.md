---
gist: "Read me when: you need to shorten the dullroar test gate and preserve coverage."
---

# Generated GitHub profile workflow

Reduce repeated parsing, fixture construction and equivalent assertions where the measurements support it. Preserve the existing full test and release paths. The [goal](goal.md) specifies what must pass.

## Baseline at b0ab036e0d4e4df3d20d5141a708ddb1ae379afc

Default branch `main`. These entries come from the tracked tree. Confirm branch protection, exact checks, timings and the complete local inventory in step 01.

- [.github/workflows/plan-preflight.yml](../../.github/workflows/plan-preflight.yml) runs on pull_request, push with jobs preflight. Entry points include `python3 scripts/plan_preflight.py --all`.
- [.github/workflows/update-repos.yml](../../.github/workflows/update-repos.yml) runs on schedule, workflow_dispatch with jobs update-readme.

Trace `.github/workflows/update-repos.yml` and `README.md` from API response to the committed profile table. Use a saved repository-list fixture to count parsing and rendering in the update command. Where format validation and repeat rendering prove the same result, give the assertion a single owner with links to both checks.

Preserve the updater schedule, credentials and visibility handling, output markers, filtering, sort order and write identity. Test with fixture input and render to scratch. Record plan-preflight coverage separately from the updater, and verify idempotence without pushing a generated profile.

## Steps

| Step | Evidence | Depends on |
| --- | --- | --- |
| [01-baseline](steps/01-baseline.md) | Test inventory, timing and candidate duplicate list | None |
| [02-reuse](steps/02-reuse.md) | Assertion map, parser counts and fixture isolation | 01-baseline |
| [03-guidance](steps/03-guidance.md) | Maintenance instructions and review decisions | 02-reuse |
| [04-verify](steps/04-verify.md) | Coverage, workflow parity and full gate results | 03-guidance |

## References

- [Ralph runner efficiency](https://github.com/dullroar/ralph-looper/pull/29) and [template efficiency](https://github.com/dullroar/repo-template/pull/13) show fixture reuse, full discovery and verification on the exact candidate.
- [LOS performance](https://github.com/dullroar/reg-driven-los-poc/pull/12) describes the baseline, assertion map and common gate. `compliance_poc` local commit `94da1e6b6530eb492391865dff952a411560dfc6` is the source prototype for counting parses, protecting mutations and refreshing changed input.
- [Ralph review workflow](https://github.com/dullroar/ralph-looper/pull/28) and [template guidance](https://github.com/dullroar/repo-template/pull/12) describe the implementation order, fresh review, decisions and shortcut log.
