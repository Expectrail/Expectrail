# Explain an invalid manual game selection before a job starts (#803)

## What changed

Manual verification checks the Godot project in Before and After before it
creates the job. If either check fails, the HTTP error now tells the page
that the job did not start. It names the affected side and directs the
developer to Check folders.

## What was run

I ran the published Verify and error-display JavaScript with stand-in
controls and HTTP replies. For an invalid Before and an invalid After, the
old reply displayed both “Nothing was run” and “Could not confirm whether
verification started.” Returning `jobStarted: false` made both cases say
“Verification did not start.” A dropped reply and a worker error still
directed the developer to Past runs. Each case made one submission request.

The new loopback HTTP regression submits each invalid side and checks
the response, job history and worker starts. The
[verification record](https://github.com/Expectrail/Expectrail/issues/803#issuecomment-7262977059)
tracks its before-and-after result and the full Linux suite.

## Not done

The page-handler run used stand-ins and exercised no gameplay.

## Files

- `expectrail/app.py`
- `tests/test_app_projects.py`
- `docs/new-work/2026-11-29-manual-game-start-status.md`
