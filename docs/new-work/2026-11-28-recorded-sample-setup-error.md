# Report a recorded sample preparation failure at the command line (#249)

## What changed

When the recorded sample cannot prepare its bundled game, the CLI reports the preparation error on stderr and returns exit 5. This gives the caller a setup diagnostic before any verification job starts. The regression runs both sample profiles with an empty executable search path so the operating system cannot find `patch`.

## What was run

Compared the public CLI and ordinary orchestrator error handlers against the sample preparation code. Checked the regression-only Git tree against `7efb2653` and confirmed that the only changed file was `tests/test_wheel_sample.py`. The [independent verification record](https://github.com/Expectrail/Expectrail/issues/249#issuecomment-7242933200) tracks the subprocess and full Linux runs.

## Not done

The authoring workspace failed before it could start Python. The regression uses a temporary job store and requires no engine run or model call.

## Files

- `expectrail/cli.py`
- `tests/test_wheel_sample.py`
- `docs/new-work/2026-11-28-recorded-sample-setup-error.md`
