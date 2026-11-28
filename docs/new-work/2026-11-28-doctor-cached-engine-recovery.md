# Recover from a broken cached Godot in doctor (#333)

## What changed

When the cached Godot fails its version check, doctor tells the user to select a new writable tools directory and run `expectrail doctor` to get the pinned engine. When an explicit engine override fails, doctor tells the user how to clear it. In either case the user can also point `EXPECTRAIL_GODOT` at a working binary of the pinned version.

## What was run

Compared doctor's lookup with the Linux and macOS acquisition helpers. Both reuse an executable already present in the selected tools directory. Checked that the regression-only Git tree adds the new test to the published source. The independent Python verification record for this change is tracked on [#333](https://github.com/Expectrail/Expectrail/issues/333#issuecomment-7240172077).

## Not done

The authoring environment had no shell when the regression and correction were staged. The regression uses disposable cached executables and exercises the suggested directory change offline. It does not download an engine.

## Files

- `expectrail/doctor.py`
- `tests/test_doctor.py`
- `docs/new-work/2026-11-28-doctor-cached-engine-recovery.md`
