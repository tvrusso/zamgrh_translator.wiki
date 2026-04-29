# New tasks pre-milestone 4


## Harden subject detection

## Make agreement strictly morphology-driven

# COMPLETED stories
## Fix token alignment
- guarantee word/token alignment from all pipeline stages
- remove hacks that worked around misalignment.

## 🟩 Story A — Pipeline: Introduce Token Objects (Non-Breaking)

### github issue https://github.com/tvrusso/zamgrh_translator/issues/23

### CLOSED as complete

### Goal
Allow grammar pipeline to access morphology features without breaking existing behavior.

### User Story
**As a** developer
**I want** pipeline steps to optionally access token metadata
(features,POS,base)
**So that** grammar rules can use morphology output

### Strategy
- Keep existing words: List[str]
- Pass parallel tokens: List[dict] into pipeline steps
- Update pipeline step signature to accept tokens
- Do not require steps to use tokens yet

### Acceptance Criteria
- All pipeline steps accept (words, tokens, lookup, eng_lookup)
- Existing behavior remains unchanged
- tokens[i] aligns with words[i] when constructed for pipeline use
- Tokens are read-only within pipeline
- All existing tests pass

## Story A1 : Remove Gloss Splitting in Token Construction

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/27

### CLOSED as complete

### Goal
Restore 1:1 token alignment with Zamgrh input words.

### Acceptance Criteria

  -  Each input word produces exactly one token
  -  Gloss is stored as a single string (may contain spaces)
  -  No change in final English output
  -  All existing tests pass


## 🟩 Story B — Grammar: Use Morphology for Unknown Plural Agreement

### github issue https://github.com/tvrusso/zamgrh_translator/issues/24

### CLOSED as complete

### Goal
Fix agreement for unknown plural subjects using morphology features.

### User Story
**As a** translator
**I want** unknown plural subjects to trigger plural verb agreement
**So that** sentences with unknown words still read correctly

### Scope
- Update fix_verb_agreement
- Possibly extend build_context

### Acceptance Criteria
- [flargz] is nice → [flargz] are nice
- Uses morphology feature ("s" suffix) for plurality
- Known-word behavior unchanged
- No regressions in existing agreement tests


## 🟨 Story — Grammar: Morphology aware "-ing" handling

### github issue https://github.com/tvrusso/zamgrh_translator/issues/25

### CLOSED as complete

### Goal
Unify all “-ing” handling using morphology instead of string hacks.

### User Story
**As a** translator
**I want** “-ing” subjects to be treated as singular
**So that** sentences are grammatically correct

### Scope

 - `find_subject_head`
 - `has_compound_subject`
 - any endswith("ing") logic
 - (optionally) insert_copula prep work


### Acceptance Criteria

 - Eating brains → singular subject ✅
 - No endswith("ing") in core logic (except fallback)
 - Uses `has_ing_suffix(token["features"])` when available
 - All existing tests pass


## 🟨 Story D (Optional) — Grammar: Progressive Copula Support

### github issue https://github.com/tvrusso/zamgrh_translator/issues/26

### CLOSED as complete

### Goal
Now that “-ing” is correctly understood, use it.

### User Story
**As a** translator
**I want** sentences with “-ing” verbs to include appropriate auxiliaries
**So that** output reads naturally in English

### Scope

 - `insert_copula`
 - possibly reuse logic from `fix_am_progressive`

Acceptance Criteria
 -  I reporting → I am reporting
 -  respects token features
 -  does NOT conflict with:
     -  `fix_am_progressive`
     -   existing copula logic

## 🟨 Story E: Replace Plural Heuristics with Morphology

### github issue https://github.com/tvrusso/zamgrh_translator/issues/28

### CLOSED as complete

### Goal

Generalize work done for unknown word plural agreement

### Scope

 -  remove .endswith("s") from:
    -   `handle_copula` (fully)
    -   `classify_subject` (partially via wrapper)
- rely on:
    -   token features when available
    -   fallback otherwise

### Acceptance Criteria

   - No regression in:
      -  pronouns
      -  known nouns

   - Unknown plurals behave correctly everywhere

## 🟨 Story F: Token-Aware POS Cleanup

### github issue https://github.com/tvrusso/zamgrh_translator/issues/29

### CLOSED as complete 

### Goal

Stop patching POS with string tricks.

### Scope

  -  remove:
```
    if len(pos) == 0 and word.endswith("ing"):
        pos = {"verb"}
```

  -  prefer:
     -   token POS
     -   fallback to lookup

### Acceptance Criteria

  - POS comes from tokens when available
  - fallback still works for test harness
  - no regressions


---
# New stories pre-milestone 4

## 🟨 Story 1 — Pipeline: Token Source of Truth (Phase 1)

### github issue https://github.com/tvrusso/zamgrh_translator/issues/30

### CLOSED as complete

### Goal
Ensure tokens are consistently available and used across the pipeline.

### Scope
- Audit pipeline functions for:
  - direct `words` usage vs token usage
- Ensure `build_context` always receives tokens
- Remove any silent assumptions that tokens may be missing (except explicit test fallback)

### Acceptance Criteria
- All grammar pipeline steps receive `tokens` via context
- No function *requires* reconstructing tokens internally
- Existing behavior unchanged


## 🟨 Story 2 — Pipeline: Eliminate Word-First Logic (Phase 2)

### github issue https://github.com/tvrusso/zamgrh_translator/issues/31

### CLOSED as complete

### Goal
Make tokens the authoritative source; words become derived.

### Scope
- Replace logic like:
  - `word.endswith(...)`
  - direct string-based POS assumptions
- Prefer:
  - token["features"]
  - token["pos"]
- Keep fallback ONLY where tokens are explicitly absent (test harness)

### Acceptance Criteria
- Core grammar logic no longer depends on string-shape heuristics
- All morphology-aware decisions come from tokens when available
- No regressions in existing tests


## 🟨 Story 3 — Test Harness: Token-Aware Execution

### github issue https://github.com/tvrusso/zamgrh_translator/issues/32

### CLOSED as complete

### Goal
Ensure tests exercise real pipeline behavior, not fallback paths.

### Scope
- Update pipeline unit tests to:
  - pass tokens into pipeline steps
  - or run through full pipeline (preferred)
- Remove reliance on `tokens=None` fallback in tests

### Acceptance Criteria
- Tests pass tokens into context where applicable
- Behavior matches real runtime pipeline
- No hidden reliance on fallback logic


## 🟨 Story 4 — Grammar: Unknown Token Feature Respect

### github issue https://github.com/tvrusso/zamgrh_translator/issues/33

### CLOSED as complete

### Goal
Ensure unknown words with morphology features participate in agreement.

### Scope
- Review agreement logic:
  - `handle_copula`
  - `handle_copula_late`
  - subject detection helpers
- Ensure:
  - token features are used even if word is unknown/bracketed

### Acceptance Criteria
- Unknown plural forms (via morphology) correctly influence agreement
- No regression for known nouns/pronouns
- Behavior consistent between known and unknown tokens


## 🟨 Story 5 — Pipeline Contract: Stage Ordering Definition

### github issue https://github.com/tvrusso/zamgrh_translator/issues/34

### CLOSED as complete

### Goal
Stabilize execution order before introducing fuzzy/phonetic logic.

### Scope
- Document and enforce ordering of:
  - morphology
  - normalization
  - copula insertion
  - agreement fixes
- Add lightweight assertions or comments where ordering matters

### Acceptance Criteria
- Pipeline stage order is explicitly defined and consistent
- No stage relies on side effects from later stages
- Safe foundation for Milestone 4 work

