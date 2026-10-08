# Exercise 1: Trim the Verbose `lookup_order` Response

*Trim a verbose 57-field tool response down to exactly the 5 fields needed for return/refund reasoning using deterministic field selection (no LLM call), and justify each kept field in a docstring that links it to the decision the tool supports.*

---

## What you start with

`starter/` is the project bootstrap scaffold. The pieces you need for Exercise 1:

- `data/lookup_order_response.json` — a real 57-field tool response from an `order_lookup` call.
- `retail_context/pruner.py` — a stub with three `# TODO (Exercise 1):` blocks.
- `tests/test_pruner.py` — the verify target.
- `tests/test_antipatterns.py::test_pruner_has_no_anthropic_import` — the AST audit that enforces the pruner stays LLM-free.

The other modules in `retail_context/` (`tokens.py`, `case_facts.py`, `compressor.py`, `assemble.py`, …) are present as later-exercise stubs. You do not edit them in this exercise. If you run `pytest tests/` against the whole suite you will see those stubs raise `NotImplementedError` — that is expected; the scoped verify command below is what to run.

## What to build

Open `starter/retail_context/pruner.py` and resolve the three TODO blocks:

1. The module-docstring justification — one sentence per kept field naming why it is decision-load-bearing for return/refund reasoning.
2. The `KEPT_FIELDS: tuple[str, ...]` constant — the exact 5 fields, in output order.
3. The `prune_lookup_order(raw: dict) -> dict` body — missing-field check raising `PrunerMissingFieldError`, then an order-preserving 5-field projection.

The pruner has **no `anthropic` import**. The AST audit will fail if you reach for an LLM to "decide" which fields to keep — the LO is *deterministic* tool pruning, and the audit is the reviewer's check that you wrote it that way.

## Verify

From inside the exercise directory (`starter/` or your in-progress copy):

```bash
pytest tests/test_pruner.py tests/test_antipatterns.py::test_pruner_has_no_anthropic_import -v
```

All five tests must pass:

- `test_pruner_keeps_exactly_the_contracted_set` — the 5-field contract.
- `test_pruned_output_preserves_declaration_order` — output dict order matches `KEPT_FIELDS`.
- `test_pruned_output_under_200_tokens` — quantified savings vs the 57-field raw.
- `test_pruner_raises_on_missing_required_field` — loud failure mode.
- `test_pruner_has_no_anthropic_import` — AST audit.

## Where to look if you get stuck

- **The 5 fields are listed inline** in the TODO comment in the module docstring. The important part is the *justification* — naming why each one matters for the return/refund decision.
- **"Why these 5 specifically?"** Each one anchors a different question the agent has to answer: *who* placed the order (identity), *when* it was placed (return window starts here), *how much* it cost (caps the refund), *where it is now* (refund vs. cancel routing), and *until when* the customer is eligible (the deadline).
- **`KEPT_FIELDS` is a `tuple`, not a `list`** because the output order is part of the contract — using an unordered container would let a future refactor silently reorder the dict.

## When you're done

The diff you produced is the entirety of Exercise 1's solution. Compare to `solution/retail_context/pruner.py` for the reference. Exercise 2 picks up from that solution.

# Exercise 2: Extract Case Facts into a Persistent Block

*Extract transactional case facts from a long transcript into a persistent 12-field Markdown block that survives compression, using an LLM call with a strict schema and a no-silent-fill failure mode.*

---

## What you start with

`starter/` is byte-identical to Exercise 1's `solution/` — your pruner is already in place. New for Exercise 2:

- `retail_context/case_facts.py` is now the active file you implement (four TODO blocks).
- `tests/test_case_facts.py` runs against the shape of `REQUIRED_FIELDS`, the `CaseFacts` dataclass, the `to_markdown()` rendering, and the `CaseFactExtractionError` contract — none of these tests make a Claude call.
- `data/transcript_48turns.json` is the same 48-turn fixture the rest of the pipeline will consume.

## What to build

Open `starter/retail_context/case_facts.py` and resolve the four TODO blocks:

1. **`REQUIRED_FIELDS`** — the 12-field tuple, in the same order you will render them in `to_markdown()`. The order is the contract; the prompt and the dataclass both follow it.
2. **`CaseFacts` dataclass + `to_markdown(self)`** — typed fields (str for IDs / status tokens / last4, float for `refund_amount_usd`), and a Markdown rendering that opens with `# Case Facts` and groups the fields by issue (Customer / Refund (resolved) / Subscription (resolved) / Payment update (active)).
3. **`_SYSTEM_PROMPT`** — a strict-schema extraction prompt: every field required, null on missing (do **not** invent), snake_case status tokens preserved verbatim, `refund_amount_usd` numeric, output JSON only.
4. **`extract(transcript, *, model=None, log_path=None)`** — call `complete_with_system`, parse the JSON, write the `case_facts_call.json` audit log if `log_path` is given, validate every required field is present and non-empty (raise `CaseFactExtractionError` listing what's missing), construct and return a `CaseFacts`.

## Verify

Without an API key (shape tests only):

```bash
pytest tests/test_case_facts.py tests/test_pruner.py tests/test_antipatterns.py::test_pruner_has_no_anthropic_import -v
```

All nine tests must pass.

If you want to exercise the live extraction (one Claude call against the 48-turn transcript, ~$0.01 on Haiku 4.5), you can run a one-liner with `ANTHROPIC_API_KEY` set:

```bash
ANTHROPIC_API_KEY=sk-ant-... python3 -c "
from pathlib import Path
from retail_context import case_facts, transcript
t = transcript.load('data/transcript_48turns.json')
facts = case_facts.extract(t, log_path=Path('runs/ex2-smoke/case_facts_call.json'))
print(facts.to_markdown())
"
```

Inspect the rendered Markdown: every required field appears in the fixed order with the right type (string for IDs, number for `refund_amount_usd`, snake_case for status tokens). `case_facts_call.json` contains the audit log.

## Where to look if you get stuck

- **The full system prompt** sits in front of one Claude call. There is no agentic loop here — the model returns one JSON object or you raise. This is structured *output*, not structured conversation.
- **Why a loud failure mode?** Silent null-fill on a missing field would mean the eval (later in the arc) confidently cites a value the model invented. The strict guard is the defense against that class of failure.
- **`_parse_json` is provided** — it handles the case where the model accidentally wraps its output in a `` ``` `` fence despite the prompt. Use it.

## When you're done

Compare to `solution/retail_context/case_facts.py` for the reference. Exercise 3 picks up from your solution to build the token counter and the resolved-segment compressor that runs alongside this block.

# Exercise 3: Build the Canonical Counter, Compress Resolved Segments, Emit budget.json

*Implement the canonical token-counting function that records its methodology, then use it to compress resolved conversation segments into structured ≤500-token summaries with a committed prompt template while preserving the active segment byte-exact, and emit a `budget.json` whose per-section numbers sum to the assembled total.*

---

## What you start with

`starter/` is byte-identical to Exercise 2's `solution/` — your pruner and your case-facts extractor are already in place. New for Exercise 3:

- `retail_context/tokens.py` — the canonical token counter. Currently a heuristic-only stub; you expand it to dispatch on `ANTHROPIC_API_KEY` presence.
- `retail_context/compressor.py` — the per-resolved-segment summarizer + the orchestrator. Two TODO bodies.
- `retail_context/prompts/compression_prompt.md` — currently a placeholder. You replace it with the structured 3-part summarization prompt.
- `retail_context/run.py:_build` — the budget-emission block is stubbed. You build the coherent `budget.json` dict and write it.

## What to build

1. **`tokens.py`** — fill in the two TODO blocks:
   - `count(text)`: when `ANTHROPIC_API_KEY` is set, call `get_client().messages.count_tokens(model=get_model(), messages=[...])` and return `int(resp.input_tokens)`. Otherwise fall back to the heuristic.
   - `methodology()`: return the descriptive string for whichever path is active. This string gets written verbatim into `budget.json` so a reviewer can interpret the numbers.

2. **`prompts/compression_prompt.md`** — write the structured prompt. The committed template is reviewed as part of the deliverable; a reviewer reads this file. The contract: outcome sentence → 3–6 bulleted facts (identifiers and amounts preserved verbatim) → resolution sentence, total ≤500 tokens, no preambles or closing remarks.

3. **`compressor.py`**:
   - `summarize_segment(segment, *, model=None)`: refuse anything whose status is not `"resolved"` (raise `ValueError`), then load the prompt and make one `complete_with_system` call. Return a `Summary` carrying the issue_id, the response text, and token counts.
   - `compress(transcript, *, model=None)`: per-segment dispatch — resolved → summarize; active → preserve byte-exact via `"\n\n".join(t.render() for t in seg.turns)`. Raise `RuntimeError` if no active segment is present.

4. **`run.py:_build`** — build the budget dict carrying `token_counter_methodology`, `baseline_tokens`, `assembled_tokens`, `reduction_pct`, `per_section_tokens`, and `compression_api`. Write `json.dumps(budget, indent=2)` to `run_dir / "budget.json"`.

## Verify

Unit-level (no API key required):

```bash
pytest tests/test_tokens.py tests/test_compressor.py tests/test_case_facts.py tests/test_pruner.py tests/test_transcript.py tests/test_antipatterns.py -v
```

All 25 of these must pass. Note that `tests/test_assemble.py` is NOT in the verify command — `assemble.py` is Exercise 4's work and is still stubbed. Running it now would fail with `NotImplementedError`, which is the expected state at this stage.

If you want to exercise the live compression and budget emission end-to-end (one extraction call + two summarization calls, ~$0.03 total on Haiku 4.5):

```bash
ANTHROPIC_API_KEY=sk-ant-... python -m retail_context.run --build
```

`--build` will run through case-facts extraction, compression, and budget emission — **but the assembly step itself is Exercise 4**, so the run terminates with `NotImplementedError` inside `assemble.build()`. To exercise just compression and budget without assembly, check `runs/<id>/budget.json` was written (this happens before `assemble.build` is called in the current `_build` flow if you wrote the budget block to emit *before* calling `build_context`).

If you'd rather verify the compression output without touching assembly at all, run this one-liner with `ANTHROPIC_API_KEY` set:

```bash
ANTHROPIC_API_KEY=sk-ant-... python3 -c "
from retail_context import compressor, transcript, tokens
t = transcript.load('data/transcript_48turns.json')
c = compressor.compress(t)
for issue, s in c.summaries.items():
    print(f'== {issue} ({s.input_tokens} in, {s.output_tokens} out, {tokens.count(s.text)} t) ==')
    print(s.text[:400])
    print()
print(f'active segment: {tokens.count(c.active_text)} tokens, issue={c.active_issue_id}')
print(f'methodology: {tokens.methodology()}')
"
```

Each resolved summary should follow the prompt's 3-part structure and clock in under 500 tokens.

## Where to look if you get stuck

- **Why is the active segment preserved byte-exact?** The whole point of tiered compression is that the *resolution-still-being-negotiated* thread cannot afford fidelity loss — a paraphrased turn might drop the line where the customer named their new card's last-4. The `summarize_segment` guard is the defense against accidentally summarizing the active thread "for consistency."
- **Why does the prompt matter?** The template is committed so reviewers can audit *intent*, not just output. A vague prompt produces grammatical-but-thin summaries that pass the token cap but fail the eval. Structure carries the load.
- **`per_section_tokens` must sum to `assembled_tokens`.** This is the coherence rule — if the per-section dict and the total disagree, the canonical counter has been bypassed somewhere. The `test_only_tokens_module_uses_count_tokens_or_heuristic` check catches the most common cause: a competing `len(x) / N` heuristic in another module.

## When you're done

Compare to `solution/retail_context/{tokens,compressor,run}.py` and `solution/retail_context/prompts/compression_prompt.md`. Exercise 4 is the capstone — it builds the assembly that wires your compressor and case-facts block into the position-aware engineered context.

# Exercise 4: Assemble the Engineered Context and Locate It on the Anatomy

*Assemble the engineered context with case facts at the top boundary, resolved summaries in the middle, and the active segment verbatim at the bottom boundary, using explicit section headers — and locate this work on the context-window anatomy diagram (Layer 2).*

This is the capstone. When you finish, `python -m retail_context.run --all` produces the full set of artifacts (`context.md`, `budget.json`, `case_facts_call.json`, `eval.jsonl`, `eval_control.jsonl`) and the README carries the writeup that ties the layout to the lost-in-the-middle effect and to Layer 2 of the context-window anatomy.

---

## What you start with

`starter/` is byte-identical to Exercise 3's `solution/` — your pruner, case-facts extractor, canonical token counter, compressor, and budget block are all in place. New for Exercise 4:

- `retail_context/assemble.py` is now the active file you implement (two TODO blocks: the header-contract dicts and the `build()` body).
- `README.md` has three writeup sections stubbed (`<!-- TODO (Exercise 4): ... -->`): the context-window anatomy diagram, "Why this layout?", and the before/after token budget table.
- The full test suite is now in scope — `tests/test_assemble.py` becomes the verify target for the assembler, and `python -m retail_context.run --all` will run end-to-end for the first time.

## What to build

1. **`assemble.py`** — fill in the two TODO blocks:
   - `RESOLVED_TITLES: dict[str, str]` and `ACTIVE_TITLES: dict[str, str]` — the exact-text header contract. `# Case Facts`, `# Resolved: Refund inquiry`, `# Resolved: Subscription cancellation`, `# Active issue: Payment-method update`. The AST audit regex-matches these strings; level-1 headings only.
   - `build(case_facts, compressed) -> AssembledContext`:
     - Top boundary: `case_facts.to_markdown()` (case-facts block).
     - Middle: each resolved-section block, in declaration order (refund → subscription), formatted as `f"{RESOLVED_TITLES[issue_id]}\n\n{summary_text}\n"`.
     - Bottom boundary: `f"{active_title}\n\n{compressed.active_text}\n"`, body byte-exact.
     - Final `markdown` = top + blank line + refund block + blank line + subscription block + blank line + active block.
     - Construct and return an `AssembledContext` with `markdown`, `case_facts_block`, `resolved_blocks`, `active_block`, and `active_raw_text=compressed.active_text` (the AST audit uses `active_raw_text` to verify the assembled active body equals the raw turns).

2. **`README.md`** — replace the three `<!-- TODO (Exercise 4): ... -->` blocks:
   - **Context-window anatomy.** A five-layer diagram (system prompt → CLAUDE.md → memory → conversation history → current turn) plus one paragraph naming which layer *this project* operates on. ASCII or Mermaid — what matters is that a reviewer can read a labeled box and find the corresponding section of `runs/<id>/context.md`.
   - **Why this layout?** 3–5 sentences citing the "lost in the middle" attention effect, the resolved-vs-active fidelity tradeoff, and the pass-complete-history baseline this project deliberately deviates from (only for resolved threads).
   - **Before / after token budget.** One line naming the methodology (sourced from `tokens.methodology()` and recorded in `budget.json`), followed by a Markdown table populated from `runs/<id>/budget.json` — per-section + assembled total + baseline + reduction percentage.

## Verify

```bash
pytest tests/ -v
ANTHROPIC_API_KEY=sk-ant-... python -m retail_context.run --all
```

What you should see:

- All 28 tests pass (2 skipped are the run-artifact tests; the `--all` run below populates them on the next pytest invocation).
- `runs/<id>/` contains five files: `context.md`, `budget.json`, `case_facts_call.json`, `eval.jsonl`, `eval_control.jsonl`.
- `eval.jsonl` shows ≥5/6 questions passing.
- `eval_control.jsonl` (Q1 + Q6 against a case-facts-stripped variant) shows **Q6 FAIL** — that's the project's main payoff. The structured `in_progress` status token for the payment-update issue lives *only* in the case-facts block; once you strip the block, the model has no way to recover that fact from the resolved summaries or the active verbatim. This is the empirical proof that the persistent block is load-bearing.

If you re-run `pytest tests/` after the `--all` run, the previously-skipped `test_assembled_context_active_segment_byte_exact` and `test_budget_json_section_counts_sum_consistently` will run against the artifacts in `runs/<id>/` and pass.

## Where to look if you get stuck

- **The header contract is part of the API the model sees.** Using `## Section` instead of `# Section` would still parse as Markdown but would change what the model picks up as a section boundary. The audit's exact-text match is the defense.
- **Why is the order refund → subscription → active and not something else?** The position contract: top boundary holds the densest structured content (case facts), middle holds the compressible-with-acceptable-fidelity-loss zone (resolved summaries, ordered by when each issue was opened in the transcript), bottom boundary holds the still-being-negotiated content where every turn matters (active verbatim, against the new user turn). Changing this order is a different concern than the one this exercise focuses on.
- **The README writeup is what makes the anatomy mapping measurable.** The diagram alone doesn't demonstrate the mapping; what does is the *map* from a labeled layer in the diagram to a corresponding section of the `context.md` you just produced. Write it so a reviewer can point at a box and find the bytes.

## When you're done

The diff you produced — `assemble.py` + the three README sections — is the entirety of Exercise 4. `solution/` is the reference and equals the original `module-02-retail-context-strategy/` repo modulo cleanup-only differences. You now hold a complete, working context strategy for a long-conversation customer-support copilot, with the auditable artifacts (`context.md`, `budget.json`, `eval.jsonl`) that a compliance reviewer or a design-review meeting would expect.
