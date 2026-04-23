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


## 🟨 Story C — Grammar: Treat “-ing” Forms as Singular Subjects

### github issue https://github.com/tvrusso/zamgrh_translator/issues/25

### Goal
Fix incorrect plural interpretation of gerund phrases.

### User Story
**As a** translator
**I want** “-ing” subjects to be treated as singular
**So that** sentences are grammatically correct

### Scope
- Update subject detection logic (e.g., simplify_subject or build_context)

### Acceptance Criteria
- Eating brains are nice → Eating brains is nice
- Words with "ing" feature treated as singular subjects
- No regression in plural noun handling
- Works for both known and normalized forms


## 🟨 Story D (Optional) — Grammar: Copula Insertion for Progressive Forms

### github issue https://github.com/tvrusso/zamgrh_translator/issues/26

### Goal
Insert appropriate copulas for present participle constructions.

### User Story
**As a** translator
**I want** sentences with “-ing” verbs to include appropriate auxiliaries
**So that** output reads naturally in English

### Scope
- Update insert_copula or related pipeline step

### Acceptance Criteria
- I reporting → I am reporting
- Works with morphology-derived "ing" feature
- Does not interfere with existing copula logic
- No regressions in current pipeline tests
