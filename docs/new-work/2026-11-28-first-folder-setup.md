# Show setup guidance for the first folder chosen in the desktop dialog (#710, #803)

## What changed

Choosing a project as the only Before or After folder now displays the existing
field check. A project without a config points the developer to **Check folders**
as soon as the dialog closes. Choosing After can also suggest a Before copy.
The chooser uses the same check as reopening a recent folder.

## What was run

I ran the page handlers from `2429f195` in V8 with a stand-in chooser and
controlled folder-check responses. Choosing an unconfigured Before sent no
field check. Choosing an unconfigured After sent the check but displayed only
“After folder selected.” Recent selections displayed the warning on either side.

The changed handlers passed eight cases covering both fields, desktop and recent
selections, and projects with and without setup. Each selection sent one check.
Both After controls still offered the Before sibling when the response included it.

The Chromium regression chooses a real fixture without its config as the only
selection on each side. The folder-drop rehearsal also checks the exact requests
for the first confirmed folder and the completed pair.

## Not done

Independent Chromium and full Linux results are tracked on #803. This handler
rehearsal used a synthetic chooser and measured no developer onboarding time.

## Files

- `expectrail/app_page.py`
- `tests/test_app_desktop_chooser.py`
- `docs/new-work/2026-11-28-first-folder-setup.md`
