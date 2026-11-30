# Warn before comparing the same checkout with a nested game (#803)

## What changed

When both fields identify the same existing checkout, the paired folder check
reports `sameCheckout`. This covers a project at the checkout root and a game
selected by its relative path in manual mode. Each side still reports its own
project readiness. The manual warning focuses the Before path so the developer
can enter another checkout, or inspect the nested game and run a deliberate
baseline.

## What was run

I ran the published folder comparison and Verify handlers with stand-in form
controls and HTTP replies shaped like the picker response for an outer checkout.
An early click on `52b38c15` sent one job request and displayed no same-copy
warning. With the revised pair response and handlers, the early click sent
zero jobs, showed the warning and focused Before. The next click sent one job.
Distinct outer checkouts proceeded on the first click. A configured project
at the root retained the chooser focus. The revised page script parsed in V8.

The loopback HTTP regression covers an outer checkout reached by two paths,
two distinct checkouts and a repeated missing path. The Chromium regression
inspects a nested Orbit game and submits one deliberate baseline. The existing
#813 verification checkout will run these regressions and full Linux discovery.

## Not done

The handler run used stand-ins. Native HTTP, Chromium and full Linux results
for this revision are pending.

## Files

- `expectrail/app.py`
- `expectrail/app_page.py`
- `tests/test_app_project_picker.py`
- `tests/test_app_desktop_chooser.py`
- `docs/app.md`
- `docs/new-work/2026-11-30-nested-checkout-comparison.md`
