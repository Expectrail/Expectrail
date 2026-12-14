# Migrate the fixer from gpt-6.1-sol to gpt-6.2-sol

## What changed

Main went red on 12 December and nothing merged for fifteen days. `tests.test_live_repair_kit` and
`tests.test_repair_live_case` raised `fixer-model-unavailable: reviewed model/price record expired`:
the November 24 price review of `gpt-6.1-sol` was valid through December 11.

On re-review the date was not the problem. `gpt-6.1-sol` is **no longer listed on the public Standard
pricing table**, so its price can no longer be sourced from public documentation. It is not listed as
deprecated in the visible part of the deprecations table, but `gpt-6.2-sol` is named throughout that
table as the recommended replacement and its model page carries a "Latest" label. Extending the window
on a model the pricing page no longer lists would be the silent substitution this control exists to
prevent, so the model moved instead.

The rates did not change. Standard remains $2.00 input and $10.00 output per million, the long-context
threshold remains 272K input tokens at 2x input and 1.5x output, and the pricing page still states a
10% regional premium. The conservative reserve is therefore unchanged at $5.50 and $16.50 per million,
and a full-context reservation still comes to **$5.842584**, byte-identical to the previous record.

The context ceiling is kept at 1,050,000 rather than lowered to the 922,000 maximum input the model
page now states, because a higher ceiling reserves more and reserving more is the safe direction.

Four live code paths pinned the old model name and all four moved, which is the part worth reviewing:

- `tools/live_repair_kit.py` `MODEL`.
- `expectrail/fixer_budget.py` line 129, the byte-bound allowlist (`gpt-4o` is kept: a deprecated-model
  test depends on it).
- `expectrail/fixer_budget.py` line 248, **the expiry control itself**, which is keyed on the model
  name. A rename that missed this line would have silently disabled the control rather than moved it.
- `expectrail/providers.py` line 326, the request shape that sets `max_completion_tokens` and
  `service_tier`.
- `expectrail/jit/pressure.py` `MODEL` and its `EXPECTRAIL_FIXER_MODEL` guard, which would otherwise
  refuse against the new record.

`tests/test_spend.py` line 96 asserts the provider's triage role list exactly; its expected value moved
with the record. The assertion is not loosened.

## What was run

With `TZ=UTC`:

- `tests.test_live_repair_kit`, `tests.test_repair_live_case`, `tests.test_fixer_invocation_cap`,
  `tests.test_spend`, `tests.test_contracts`, `tests.test_byo_output_limit`,
  `tests.test_llm_patch_bound`, `tests.test_capabilities` -> 167 tests, OK, 4 skipped.
- `tests.test_jit_pixel_pressure`, `tests.test_jit_pressure_proposal`, `tests.test_jit_pixel_envelope`,
  `tests.test_jit_rules` -> 101 tests, OK.
- `tests.test_jit_measure`, `tests.test_jit_counting_rerun`, `tests.test_capabilities` -> 65 tests, OK.
- The expiry control exercised directly against the new record, with `urllib.request.build_opener`
  spied on to see whether a request was attempted at all:
    2026-12-14  request attempted   model metadata unavailable (the check blocked the network)
    2027-01-15  request attempted   same
    2027-01-16  NO request made     reviewed model/price record expired; no fallback
  So admission passes the date gate through January 15 inclusive and stops before any HTTP request
  from January 16. The control moved with the rename rather than being disabled by it.
- The full suite was not run here; the merge guard runs it on the merged result.

## Why the ledger and the JiT note still name the old model

The first version of this change also renamed the model in `docs/capabilities.md`,
`docs/capabilities.json` and `docs/jit.md`. Those three files total 282,629 bytes, and
`tests.test_evidence_storage.RepositoryEvidenceTest.test_pr_docs_evidence_stays_within_reviewed_budget`
charges a pull request for the whole size of every non-manifest docs file it touches. With them the
charge was 306,769 bytes against a limit of 262,144, so CI failed on `a78a1522`.

`docs/evidence-storage.md` is explicit that a pull request cannot exempt its own payload, so the
answer is to carry fewer bytes rather than to touch the guard. Those three files are reverted here
and their prose still reads `gpt-6.1-sol`, which is now inaccurate but describes rather than
controls anything. They can land in follow-up changes that stay under the limit:
`docs/capabilities.md` with `docs/capabilities.json` is 161,854 bytes, and `docs/jit.md` alone is
120,775.

This change now charges 24,140 bytes, confirmed with
`python3 tools/evidence_storage.py budget --base 8860a6a` returning no errors.

## Not done

The expiry check is still keyed on a single model name (`fixer_budget.py` line 248). That is the
fragility which produced this outage: a model rename silently takes the control with it, and a model
added without touching that line would carry no expiry at all. It should apply to any active priced
model with a `validUntil`. That is a change to a spend control's logic rather than its data, so it is
left for its own reviewed change rather than folded into an unblocking fix.

Records of past events keep the old model name on purpose and were not edited:
`contracts/examples/fixer-invocation-current-model.json` (a recorded invocation),
`docs/new-work/2026-11-16-live-repair-kit.md` (another change's entry),
`docs/release/truth-pass.md` and the files under `docs/release/sources/`.
`agents/outside_judge.py` keeps it in the outside-model benchmark's own price table, which prices that
benchmark's historical run and not the fixer.

## Files

`contracts/examples/provider-capabilities/openai.json`, `docs/live-repair/price-provenance.txt`,
`docs/live-repair/RUN-SHEET.md`, `docs/live-repair.md`, `expectrail/fixer_budget.py`,
`expectrail/providers.py`, `expectrail/jit/pressure.py`, `tools/live_repair_kit.py`,
`tests/test_spend.py`.
