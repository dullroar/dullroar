---
gist: "Read me when: you check how the full test level of this repository was declared and proved."
---

# Declaration record

The repository has a plan checker and one unit test file. The full level lists both.

runner-commit: 866c80f162ca8697a345dbeb5933a33c8434e8ce
validator: ok
full-level: passed
verdict: fresh

## Commands

- `python3 scripts/plan_preflight.py --all` (under 1 s)
- `python3 tests/test_plan_preflight.py` (under 1 s)

`timeout_minutes` is 10, the minimum.

## Proof

- Declaration commit: `eb98121d5ba2894470c32fc4729f24e5404f440a`.
- `python3 -I <runner>/lib/levels.py validate test-levels.toml` printed `levels: ok`.
- `python3 -I <runner>/lib/checkpoint.py check . test-levels <scratch>/rt/test-levels <head> --level full` ended with `CHECK PASSED`.
- `python3 -I <runner>/lib/evidence.py status . test-levels <scratch>/rt/test-levels` printed `verdict fresh`.

## Skipped checks

- `scripts/build_indexes.py` and `scripts/check_context.py` do not exist here. Reason: this repository has no such scripts. Remaining risk: none. Next check: none.
- `ci_only`: none. The CI job runs the first command only.
