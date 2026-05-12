# 🧱 Epic: Harden Subject Detection

## All phases of this epic completed as of 11 May 2026

---

# 🔹 Phase 0 — Test Harness (must come first)

## Task 0.1 — Add helper test support for subject detection

### Goal
Enable direct testing of:
- find_subject_head
- detect_subject
- classify_subject_with_context

### Requirements
- Harness must construct:
  - result_so_far
  - result_tokens_so_far
  - context_tokens
  - full context object (same shape as pipeline)

### Acceptance Criteria
- Can write tests like:
  ({result_so_far: ["the", "dog"]}, ("dog", <token>))
  ({result_so_far: ["dogs"]}, (True, False))
- No use of find_token_for_word anywhere
- Tokens always aligned with words

---

## Task 0.2 — Normalize context construction rules

### Goal
Make test context deterministic regardless of input shape

### Rules
1. If result_so_far missing → build from prev2, prev
2. If prev / prev2 missing → derive from result_so_far
3. Always build:
   - result_tokens_so_far
   - context_tokens

### Acceptance Criteria
- Both styles work:
  - legacy (prev, prev2)
  - modern (result_so_far)
- No missing token cases

---

# 🔹 Phase 1 — Make subject detection single-source

## Task 1.1 — Remove duplicate subject discovery

### Goal
detect_subject must NOT call find_subject_head

### Acceptance Criteria
- Uses only:
  - context_subject_word
  - context_subject_token
- No internal scanning logic

---

## Task 1.2 — Ensure find_subject_head returns word + token

### Acceptance Criteria
Returns:
(subject_word, subject_token)
- No follow-up lookup anywhere

---

# 🔹 Phase 2 — Define subject boundary rules

## Task 2.1 — Formalize backward scan behavior

### Rules
- Stop only on definite boundaries, not ambiguous ones
  - Stop if:
    - POS contains aux and NOT noun
    - POS contains verb and NOT noun
  - Do NOT stop if:
    - token is ambiguous ({"noun", "verb"} or {"noun", "aux"})
- Skip:
  - determiners
  - conjunctions
  - modifiers
- Handle:
  - gerunds
  - nouns
  - pronouns

### Acceptance Tests
("the big dog runs", subject="dog")
("the eating zombies run", subject="zombies")
("eating zombies run", subject="zombies")

---

## Task 2.2 — Stabilize "ing" word handling

### Goal
Disambiguate:
- word as modifier ("ing" word is participle (adjective))
- gerund as subject ("ing" word is gerund (noun))

### Acceptance Tests
("eating is fun", subject="eating")
("eating brains is fun", subject="eating")
("the eating zombies run", subject="zombies")
("eating zombies run", subject="zombies")   << NO!

### CAUTION

Problem may not be well defined:
 - "eating zombies are happy" --> "eating" is modifier
 - "eating brains is nice"    --> "eating" is subject

Both are `"eating" <plural noun> <copula> <adjective>`

Cannot determine this from surface cues!
Do not attempt to "fix" this with shallow fixes, better to leave it
"wrong" for some and "right" for others and address properly later!

### Gerund Handling Constraint
Gerund interpretation (subject vs modifier) is not reliably
determinable from local surface structure.

Therefore:
- Prefer noun heads over gerunds when both are present
- Only promote gerunds when:
  -  no noun candidate exists to the right, and
  -  the gerund is not clearly acting as a modifier (e.g. after a determiner)
- Do not introduce heuristics that attempt semantic disambiguation
---

# 🔹 Phase 3 — Compound subject handling

## Task 3.1 — Improve compound detection

### Goal
Detect:
 - X and Y where X or Y is the subject head
Do NOT attempt:
 - long-range coordination
 - list parsing
 - punctuation handling

### Acceptance Tests
("dogs and cats run", has_subject=True, third_person=False)
("the dog and cat run", has_subject=True, third_person=False)

---

## Task 3.2 — Ensure plurality override

### Rule
Compound subject → NOT third-person singular

### Acceptance Criteria
Overrides token morphology

---

# 🔹 Phase 4 — Pronoun correctness

## Task 4.1 — Centralize pronoun classification

### Goal
Eliminate scattered logic

### Implementation
PRONOUN_MAP =
- I → False
- you → False
- he → True
- she → True
- it → True
- we → False
- they → False

### Acceptance Tests
("he runs", third_person=True)
("they run", third_person=False)
("I run", third_person=False)

---

# 🔹 Phase 5 — Remove weak heuristics

## Task 5.1 — Eliminate endswith("s") fallback (when token exists)

### Rule
- Token features are authoritative
- String heuristics = fallback only

### Acceptance Criteria
- Morphology decisions come from token features
- Heuristic path explicitly tested

---

# 🔹 Phase 6 — Make detection pure

## Task 6.1 — Remove context mutation

### Goal
Helpers are side-effect free

### Acceptance Criteria
- No mutation like:
  context["has_subject"] = ...
- Only return values:
  (has_subject, is_third_person)

---

# 🔹 Phase 7 — Add direct unit tests

## Task 7.1 — find_subject_head tests
["the", "dog"] → "dog"
["dogs"] → "dogs"
["dogs", "and", "cats"] → "dogs"

---

## Task 7.2 — detect_subject tests
["he"] → (True, True)
["they"] → (True, False)
["dogs"] → (True, False)

---

## Task 7.3 — edge cases
["running"] → (True, False)
["the", "running", "dog"] → (True, True)

---

# 🔹 Phase 8 — Final cleanup

## Task 8.1 — Remove fallback paths

### Remove
- redundant subject scans
- legacy heuristics
- unreachable defensive branches

### Acceptance Criteria
- Single execution path
- No “best guess” logic

---

# 🧠 Definition of Done

- Deterministic (no fallback ambiguity)
- Token-driven (not string-driven)
- Fully unit-tested directly
- Side-effect free
- Single-pass, no redundant scanning

---

# 🚀 Suggested execution order

1. Phase 0 — Test harness
2. Phase 1 — Single source
3. Phase 2 — Boundary rules
4. Phase 3–4 — Compound + pronouns
5. Phase 5 — Remove heuristics
6. Phase 6–8 — Cleanup and polish
