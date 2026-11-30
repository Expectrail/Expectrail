# Keep a recent folder's warning when a replacement chooser closes (#803)

## What changed

Opening a chooser can leave the selected folder in place. If its check is still
pending, the app now shows the result beside that folder after the chooser is
canceled or the replacement is invalid. The separate action message still
explains what happened in the chooser. Editing the field or selecting another
folder discards the previous selection's result.

## What was run

I ran the published folder handlers from `295c183d` in V8 with controlled
folder-check and chooser replies. For a moved or draft recent folder on either
side, closing the chooser without a replacement lost the warning whenever the
check returned during or after the chooser. Receiving the check before opening
the chooser preserved the warning.

The published page failed 16 of 54 cases. The changed page passed all 54,
covering both fields, moved, draft and valid folders, three reply timings,
cancellation, invalid replacements and manual edits. Another 18 cases on the
changed page confirmed that accepting a new folder clears the old warning.

The browser regression holds the real folder-check reply while a stand-in
native chooser is canceled for Before or rejects a replacement for After.
It checks the original path, its warning and the chooser message separately.

## Not done

Independent Chromium and full Linux results are tracked on #803.

## Files

- `expectrail/app_page.py`
- `tests/test_app_desktop_chooser.py`
- `docs/new-work/2026-11-28-recent-folder-chooser-cancel.md`
