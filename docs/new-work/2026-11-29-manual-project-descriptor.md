# Use Godot descriptor selections with manual paths (#803)

## What changed

Check folders and Verify now ask the picker for the containing directory
when a developer enters a `project.godot` path in manual mode. The page
uses that directory for the corresponding checkout. An unconfigured
project can use the game, route and check paths supplied in the form.
A descriptor the picker cannot resolve produces a message beside the
affected inspection or stops Verify before submission.

## What was run

On `c1abb4ce` the Chromium regression failed to find the manually selected
project. On the first correction, Chromium inspected both versions and
submitted one baseline with both containing folders. Full Linux discovery
then failed the existing manual HTTP checkout test (6,136 tests, 49 skips,
one failure). That test expects direct manual API calls to supply folders.
The revised change resolves descriptors in the page and preserves that
contract. [Independent run](https://github.com/Expectrail/Expectrail/issues/803#issuecomment-7264565295)

I ran the revised Check folders and Verify handlers with stand-in controls
and picker replies. They sent the expected paths for a descriptor on either
or both sides, ordinary directories, configured selections and a Windows
path. I also checked single-side inspection, an unavailable descriptor, a
lost picker reply, editing during inspection and Verify while the paired
check was pending. Chromium and Linux discovery on this revision are pending.

## Not done

The browser rehearsal uses the test replay backend. Gameplay repair and
an unaided developer session remain separate acceptance work.

## Files

- `expectrail/app_page.py`
- `tests/test_app_desktop_chooser.py`
- `docs/new-work/2026-11-29-manual-project-descriptor.md`
