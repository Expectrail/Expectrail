# Explain manual descriptor selections in the app and guide (#803)

## What changed

The manual path form explains which folder the game, routes and checks are
relative to when someone enters a `project.godot` file. The guide shows how
to select manual entry for a project with existing routes and approved checks.
It gives the game path for a project at the checkout root and explains how
to enter a nested game path.

## What was run

On `f4d3d912`, the manual form directed users to enter folder paths. I compared
the revised form and guide with the recorded Chromium rehearsal. In that run,
both inputs pointed to the unconfigured project's descriptor, both inspection
panels found the game and checks, and Verify submitted one baseline job with
the containing directory on both sides. I also checked the guide against the
request reader, which uses Before's routes and checks to judge both versions.
[Independent verification](https://github.com/Expectrail/Expectrail/issues/803#issuecomment-7265088705)

A source comparison confirmed the page's script is identical to the published
script. The guide edits also apply to the integrator's queued After-configuration
revision `ed5eeee7`. The new wording still awaits Chromium and full Linux
discovery on its exact tree.

## Not done

The automated rehearsal covers the form's behavior. An unaided developer
trial remains part of #710.

## Files

- `expectrail/app_page.py`
- `docs/app.md`
- `docs/new-work/2026-11-30-manual-descriptor-guidance.md`
