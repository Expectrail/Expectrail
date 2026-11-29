# Clear an interrupted folder check after the pair is checked (#803)

## What changed

If the first folder check failed, its error could stay beside Before or After even after the server checked both folders successfully. The app now puts that error in the selected field’s problem text. A later check replaces it with the result for that folder. A cancellation or invalid choice in the desktop dialog keeps its own message.

## What was run

I exercised the published and corrected page handlers in V8 with stand-in fields and controlled API replies. The 24 cases covered either field, a desktop or recent selection, a same-copy or distinct pair, and three outcomes while the first check was pending. With no replacement chooser, the published page kept the interrupted-check error after the pair succeeded. With a cancelled or invalid replacement, it lost the check error before recovery. The corrected handlers passed all 24 cases. Each made one single-folder check and one paired check. The same-copy notice still offered a baseline and the distinct pair cleared it.

The Chromium regression selects a configured folder in the desktop chooser, returns HTTP 503 for the first check, and then supplies the same folder on the other side. It checks both field orders, the same-copy notice, the cleared error, the selected path and the empty job history. The [issue run log](https://github.com/Expectrail/Expectrail/issues/803) tracks independent Chromium and full Linux verification by source tree.

## Not done

The V8 run used controlled replies. This workspace could not start the local Chromium rehearsal or Linux suite.

## Files

- `expectrail/app_page.py`
- `tests/test_app_desktop_chooser.py`
- `docs/new-work/2026-11-29-folder-check-recovery.md`
