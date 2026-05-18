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
