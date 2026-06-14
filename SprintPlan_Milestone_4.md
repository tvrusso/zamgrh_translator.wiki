# Milestone 4, Sprint 1

## 1: Define Unknown Word Representation (core contract)
### COMPLETE

Before any matching logic, lock this down.

- Decide:
  - How unknown words appear in tokens (pos, features, flags?)
  - Whether they carry metadata like:
    - "unknown": True
    - "confidence": 0 (future)
    - "candidates": None (reserved)

- Define how they flow through:
  - subject detection
  - verb agreement
  - rendering

👉 Goal: unknowns don’t break invariants (like tokens always existing)

### Implementation notes
- Add unknown: bool and candidates: None to all tokens
- Set unknown explicitly during token creation
- Replace POS-based unknown detection with token["unknown"] where equivalent
- Do not modify pipeline structure, word handling, or token usage patterns

### Acceptance criteria:
- No behavior change in existing tests (strict)
- No reliance on len(pos)==0 for unknown detection
- Tokens carry explicit unknown state

---

## 2. Implement Basic Pass-Through + Marking

### COMPLETE

Start simple, not smart.
   - Behavior:
     - Unknown words pass through unchanged
     - Optionally marked (e.g. [flargh])
   - Configurable:
     - raw pass-through vs marked output

👉 This gives you graceful degradation immediately, even before
matching

### Unknown Rendering Policy (Phase 1)

- Unknown tokens are rendered using their raw surface form
- Morphological analysis of unknown tokens is retained internally
  but does NOT affect rendering
- Example:
  - Input: flarghz
  - Token:
      raw: "flarghz"
      base: "flargh"
      features: {"form": ["s"]}
      unknown: True
  - Output: [flarghz]

---

## 3. Add Edit Distance Matching (bounded + ranked)

### COMPLETE!

Your first “intelligence” layer.
   - Implement:
     -   Levenshtein (or use a library if allowed)
         - consider https://pypi.org/project/python-Levenshtein/ (GPL)
         - consider https://pypi.org/project/RapidFuzz/ (MIT license)
         - prefer rapidfuzz just to keep our choice of license open
   - Add constraints:
     -   max distance (e.g. ≤2)
     -   length-aware thresholds
   - Return:
     -   ranked candidate list (not just best match)

👉 Important: don’t auto-replace yet—just surface candidates in token

---

## 4. Integrate Dictionary Lookup Pipeline for Candidates

### COMPLETE!

Bridge matching → system behavior.
  -  For each candidate:
     -   attach dictionary entry (POS, features, etc.)
  -  Store in token:
     ```
      "candidates": [
         {"word": "brain", "score": 0.8, "token": {...}},
        ...
     ]
     ```

👉 This lets later stages optionally use candidates without committing

---

## 5. Define Fallback Resolution Strategy (decision layer)

### COMPLETE!

This is where behavior becomes coherent.
Decide rules like:
  -  When do we:
     -   keep unknown as-is?
     -   substitute best candidate?
     -   require high confidence?

Example policy:
    - high confidence → replace
    - medium → keep + annotate
    - low → pass-through

👉 Keep this separate from matching (important design boundary)

---

## (Optional but high-value) 6. Add Logging / Debug Trace for Unknown Handling

### COMPLETE (minimal)

You’ll want visibility early.
  -  For each unknown:
     -   show candidates
     -   show chosen action
  -  Integrate into existing debug pipeline

# Milestone 4, Sprint 2

## 1. POS-Aware Candidate Filtering (high priority)

### COMPLETE

Right now, resolution is blind to grammar context.

Goal: Use surrounding tokens to bias or filter candidates.
 -   Prefer candidates whose POS fits context:
     -   After determiner → noun
     -   After subject → verb

    Don’t hard-reject initially—just re-rank

👉 This will dramatically improve correctness without touching scoring yet.

## 2. Candidate Re-ranking Layer (before resolution)

### COMPLETE

Separate finding from choosing more cleanly.

Goal: Introduce a scoring adjustment step before choose_resolution.
   - Inputs:
     -   edit distance score
     -   POS compatibility (from task 1)
     -   maybe word frequency later
   - Output:
     -   adjusted score or ordering

👉 Keeps choose_resolution simple while making results smarter.

## 3. Resolution Policy Tuning Framework

### COMPLETE

You already hit the “zambh vs zamb!h” issue.

Goal: Make policy tunable without code edits.
  -  Move thresholds into config:
    - high_confidence = 0.9
    - medium_confidence = 0.75

    Add test cases specifically for boundary behavior

👉 Sets you up for later experimentation without breaking things.

## 4. Unknown Token Lifecycle Audit

### COMPLETE

Right now unknowns behave well, but the rules are implicit.

Goal: Make unknown handling explicitly consistent across pipeline.
   - Verify:
     -   subject detection
     -   verb agreement
     -   article insertion

   - Decide:
     -   Should unknown nouns be treated as nouns?
     -   Should unknown verbs ever exist?

👉 This avoids subtle grammar corruption later.

## 5. Multi-Token Gloss Handling (alignment safety)

### COMPLETE

You already noticed this risk—good catch.

Goal: Make multi-word glosses explicit and safe.

Options:
  -  Mark tokens with word: "look up" but also:
     -   word_parts: ["look", "up"]
     OR introduce a “composite token” concept

👉 This prevents future bugs in:
  -  invariants
  -  grammar steps
  -  alignment assumptions

## 6. Enhanced Debug Trace (structured, not verbose)

### COMPLETE

What you have is good—but you’ll soon want targeted insight.

Goal: Make debug output more composable.

Add:
   - token ID or index
   - before/after snapshot (minimal diff)
   - optional “reason” field in decisions:
     ```
     decision: replace (score=0.92, pos_match=True)
     ```

👉 Helps when POS-awareness and re-ranking land.

# Sprint 3 Plan — Unknown Policy & Grammar Alignment

## 🎯 Sprint Goal
Make unknown token behavior **explicit, consistent, and policy-driven** across the grammar pipeline.

Shift from:
- implicit / emergent behavior

To:
- defined, testable rules governing how unknowns influence grammar

---

## 1. Define Unknown Token Policy (FOUNDATIONAL)

### COMPLETE

### Goal
Create a single, explicit specification for how unknown tokens behave.

### Tasks
- Define unknown token categories:
  - fully unknown (no candidates)
  - medium-confidence (annotated)
  - high-confidence (replaced → no longer unknown)

- Decide and document:
  - Do unknown tokens participate in:
    - subject detection?
    - verb agreement?
    - article insertion?
    - copula insertion?
  - Should unknown tokens have:
    - no POS (current)
    - fallback POS (e.g., noun?)
    - context-derived POS?

- Define confidence-aware behavior:
  - high-confidence → treated as normal tokens
  - medium-confidence → weak signal or ignored?
  - unknown → ignored or fallback?

### Deliverable
- “Unknown Policy” section in docs
- No code changes yet (design first)

---

## 2. Add Resolution Confidence Signal to Tokens

### COMPLETE
### Goal
Make resolution confidence visible to downstream grammar steps.

### Tasks
- Extend token structure:
  - add `resolution_confidence` field (float or enum)
    - e.g.:
      - 1.0 for known words
      - candidate score for replacements
      - 0.0  for unknown and annotated unknowns

- Ensure:
  - replace → inherits candidate confidence
  - annotate → retains candidate scores
  - pass-through → marked low/none

### Deliverable
- Tokens carry explicit confidence signal
- No behavior change yet

---

## 3. Align Subject Detection with Policy

### COMPLETE

### Goal
Make `find_subject_head` consistent with Unknown Policy.

### Tasks
- Decide:
  - should unknown tokens be:
    - fallback subjects (current)?
    - ignored entirely?
    - allowed only if no better candidate?

- Update logic accordingly:
  - remove implicit fallback behavior if needed
  - or formalize it using confidence

- Optional:
  - flag low-confidence subjects in context:
    - e.g. `subject_confidence: low`

### Tests
- unknown subject vs known subject precedence
- medium-confidence subject behavior
- no-subject scenarios

---

## 4. Align Verb Agreement with Policy

### Goal
Ensure unknowns influence agreement *intentionally*, not accidentally.

### Tasks
- Update `detect_subject` / `classify_subject_with_context`:
  - respect confidence if present
  - avoid treating unknowns as strong third-person signals by default

- Decide:
  - should low-confidence subjects drive agreement?
    - yes → weakly?
    - no → skip agreement?

- Remove dead fallback:
  - string-based `"endswith('s')"` logic

### Tests
- unknown subject → agreement behavior
- medium-confidence subject → agreement behavior
- no subject → no agreement

---

## 5. Normalize Copula Insertion Behavior

### Goal
Make `insert_copula` consistent with Unknown Policy.

### Tasks
- Remove dead `is_unknown` logic
- Decide:
  - should unknown tokens ever trigger copula insertion?
    - probably no (safe default)
    - or only if confidence ≥ threshold

- Add debug signal:
    if debug >= 2 and token["unknown"]:
        print("  [copula skipped: unknown token]")

### Tests
- unknown + adjective → behavior defined
- known noun + unknown adj → behavior defined

---

## 6. Standardize Unknown Handling Across Grammar Steps

### Goal
Eliminate inconsistent handling of unknowns across pipeline.

### Tasks
Audit and align:
- `insert_articles`
- `fix_determiners`
- `fix_object_pronouns`
- `fix_prepositions`

For each:
- explicitly decide:
  - ignore unknowns
  - treat as fallback POS
  - or use confidence

- remove implicit reliance on:
  - empty POS
  - string-only heuristics

### Deliverable
- Consistent pattern across all steps

---

## 7. Introduce Optional Fallback POS (EXPERIMENTAL)

### Goal
Test whether assigning a fallback POS improves grammar.

### Tasks
- Add optional mechanism:
  - e.g. unknown → `{pos: {"noun"}}` (configurable)

- Gate behind flag:
  - `use_fallback_pos_for_unknowns = False`

- Evaluate impact on:
  - article insertion
  - agreement
  - copula

### Deliverable
- Experimental toggle, not default behavior

---

## 8. Morphology Policy Alignment

### Goal
Make morphology consistent with grammar expectations.

### Tasks
- Decide:
  - should unknowns support `!ng` like they do `z`?
- Option:
  - allow `!ng` → `form: ["ing"]` without requiring known verb

- Ensure:
  - grammar steps relying on morphology behave consistently

### Tests
- unknown `!ng` tokens in progressive contexts

---

## 9. Add Targeted Tests for Unknown Behavior

### Goal
Lock in policy with explicit test coverage.

### Add tests for:
- unknown subject handling
- unknown object handling
- medium-confidence vs high-confidence behavior
- unknown + grammar step interactions:
  - agreement
  - articles
  - copula

- confidence-aware scenarios:
  - same sentence, different thresholds → different grammar outcomes

---

## 🚫 Explicitly Deferred (NOT Sprint 3)

- Phonetic matching
- Dictionary expansion
- Deep syntax / parsing
- Major grammar rewrites

---

## ✅ Definition of Done

- Unknown behavior is:
  - documented
  - consistent across pipeline
  - test-covered

- No pipeline step:
  - relies on accidental properties (e.g. empty POS)
  - contradicts another step’s handling of unknowns

- Debug output remains clear and interpretable

---

## 💡 Expected Outcome

After Sprint 3:
- The system will behave **predictably** with unknown inputs
- Grammar decisions will be **intentional, not emergent**
- Future improvements (phonetics, better scoring) will plug into a **stable framework**
