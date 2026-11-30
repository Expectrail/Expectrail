# Explain the same-copy choice in the local app guide (#803)

## What changed

The Verify step explains how to choose an earlier copy or run a deliberate baseline when Before and After point to the same folder. It also explains why an early click on Verify can leave the app waiting for another choice.

## What was run

I checked the guide against the [independent Chromium rehearsal](https://github.com/Expectrail/Expectrail/issues/803#issuecomment-7250860040) on `a0347b4e` and the [recorded click sequence](https://github.com/Expectrail/Expectrail/issues/803#issuecomment-7097180407). An early click on a matching pair issued zero job requests. Selecting Verify again for a ready pair submitted one baseline job. Choosing an earlier Before instead cleared the notice.

I checked that the Verify-step edit applies independently to the current guide and the integrator’s queued After-configuration guide at `ed5eeee7`. The other change edits the folder-selection step.

## Not done

The Chromium evidence covers an automated user flow. The unaided developer trial is tracked in #710.

## Files

- `docs/app.md`
- `docs/new-work/2026-11-29-app-same-copy-guide.md`
