# Require a resolved checkout before Verify submits a comparison (#803)

## What changed

Verify now uses the paired folder check to identify an unresolved Before or After
checkout and focuses that field. Previously the picker could reject a relative
path while the job builder resolved it from the app process's working directory.
That allowed the same project to be submitted twice without the same-copy warning.
Verify retries the lookup so a missing folder can become available without retyping.
A resolved checkout can still contain a nested game.

The renderer-warning browser test now creates three configured projects in its
temporary directory. It sends those paths through the real folder check and
keeps its renderer and job stand-ins. It also checks that both job requests
contain the selected Before and replacement After paths.

## What was run

I exercised the complete published page script at `90e7a9e5` in V8 with stand-ins
for the DOM and HTTP service. With Before set to `.` and After to an absolute game
path, the picker response reported a path error for Before. Verify sent one job
request in manual and configured modes, both with the folder check pending and
after it had settled.

With the updated response and script, a relative Before or After received focus
and no job or inspection request was sent by Verify. Correcting the field to the
other checkout showed the same-copy warning before a deliberate second click
submitted one job. A missing checkout becoming available on retry also showed
the warning. Two distinct resolved checkouts submitted one job on the first click.

Builder two passed the focused HTTP test and chooser rehearsal in Chromium
156.0.8078.79 on tree `adb53f2a`. Full Linux discovery against `e75394e7`
ran 6,138 tests with 49 skips and one failure. The renderer-warning test used
fixed absolute paths without creating their directories. The real picker rejected
the selection before the test's renderer stand-in received an inspection.

I ran the candidate page script in V8 with simulated picker and renderer replies.
With unresolved paths Verify sent zero inspections and zero jobs. With three
distinct resolved projects the renderer warning appeared on the first selection
and again after changing After. Acknowledging the warning sent one job. A matching
renderer then sent one job on the first click. Both requests used the replacement
After path.

## Not done

The revised fixture needs a native Chromium run at both viewport sizes and full
Linux discovery on this tree.

## Files

- `expectrail/app.py`
- `expectrail/app_page.py`
- `tests/test_recorded_renderer_drift.py`
- `tests/test_app_project_picker.py`
- `tests/test_app_desktop_chooser.py`
- `docs/app.md`
- `docs/new-work/2026-11-30-verify-resolved-checkouts.md`
