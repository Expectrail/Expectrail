# Explain unavailable findings when reopening a local run (#370)

## What changed

A completed job keeps its decision in the job status. The app reads the
per-check observer results from the saved findings. When the status names
an output but the app cannot read valid findings from it, the current
result and Past runs explain that observer participation is unknown.
The developer can still read the saved decision.

## What was run

The [earlier HTTP regression](https://github.com/Expectrail/Expectrail/issues/370#issuecomment-7230409037)
recorded an engine rejection with zero calls to the configured recorded
observer. Full Linux discovery on that revision passed with 6,127 tests
and 57 skips.

For this change, I compared the candidate with `856bda1b`. The comparison
found two added lines in the formatter and one added HTTP test. Removing
the additions recovered both original files byte for byte. The new test
moves the findings file out of the way in a temporary job store and checks
the saved verdict and observer message in both HTTP responses. The
[verification thread](https://github.com/Expectrail/Expectrail/issues/370#issuecomment-7260441027)
tracks the focused regression and full Linux discovery for this change.

## Not done

The HTTP fixture uses a stand-in replay and a recorded observer. It does
not measure live vision accuracy or unaided use of the browser.

## Files

- `expectrail/app.py`
- `tests/test_app.py`
- `docs/new-work/2026-11-29-app-unavailable-findings.md`
