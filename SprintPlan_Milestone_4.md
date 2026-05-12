# Milsetone 4, Sprint 1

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

You’ll want visibility early.
  -  For each unknown:
     -   show candidates
     -   show chosen action
  -  Integrate into existing debug pipeline
