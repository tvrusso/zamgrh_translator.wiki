# 🚀 Sprint 1 — Morphology Foundations

## 🎯 Goal
Establish a reliable, testable foundation for morphology by:
- fixing plural normalization
- introducing gerund recognition
- stabilizing the morphology interface

This sprint prioritizes **correctness and predictability over completeness**.

---

## 📦 Scope (STRICT)

### ✅ Included
- Plural normalization (rule-based, no phonetics)
- Gerund (`!ng`) recognition
- normalize_morphology contract definition

### 🚫 Excluded
- Grammar pipeline changes
- Pronoun handling
- Article insertion
- Phonetic rules
- Translation quality improvements

---

# 🧩 User Stories

---

## 🟦 Story 1 — Plural Normalization Rewrite

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/11

**As a** translator
**I want** plural Zamgrh words normalized to singular base forms
**So that** dictionary lookup works without duplicate entries

### Acceptance Criteria
- `abbarz` → base `abbar`, feature `{number: plural}`
- Singular words remain unchanged
- Does NOT misclassify unrelated words:
  - `"anz"` is NOT treated as plural of `"an"`
- No reliance on dictionary presence for correctness
- Existing plural-related tests pass
- New edge case tests added

### Implementation Notes
- Replace naive `endswith("z")` logic
- Introduce stricter rule:
  - only strip `z` if resulting base is valid OR matches safe pattern
- Keep logic deterministic and simple

---

## 🟩 Story 2 — "Gerund" Recognition (`!ng`)

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/12
### CLOSED as complete

**As a** translator
**I want** Zamgrh `!ng` forms recognized as gerunds
**So that** continuous and adjectival verb forms translate correctly

### Acceptance Criteria
- `barg!ng` → base `barg`, feature `{"form": "ing"}`
- Works for:
  - known verbs
  - unknown verbs (graceful fallback)
- Does not break existing translations
- Enables pipeline to produce:
  - “eating zombie”
  - “is eating” (where applicable)

### Implementation Notes
- Detect suffix `!ng`
- Strip → normalize → attach feature
- Do NOT attempt tense handling yet
- Do not actually use "form: gerund" as that is not really correct
  (could be participle not gerund), use "form": "ing" instead.  Let
  grammar pipeline do the POS determination.

---

## 🟨 Story 3 — normalize_morphology Contract

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/13

CLOSED as complete


**As a** developer
**I want** a stable and well-defined morphology interface
**So that** pipeline and structure logic behave consistently

### Acceptance Criteria
- Function guarantees:
  - returns `(base, features)`
- Features include (when applicable):
  - `number`: `"singular"` | `"plural"`
  - `form`: `"ing"` (extensible later)
- No silent shape changes to return values
- Documented behavior (docstring or markdown)
- No regressions in:
  - `zamgrh_to_english`
  - `zamgrh_to_structure`

### Implementation Notes
- This is partly refactor, partly documentation
- Avoid expanding scope beyond current needs

---
## 🟩 Story 4 — Normalize Plural “You” Rendering

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/14

**As a** translator
**I want** plural “you” forms to render as “you”
**So that** English output avoids incorrect forms like “yous”

### Background
- Current behavior:
  - `gaa` → "you"
  - `gaaz` / `gahz` → "yous"
- This comes from a special-case rule in `render_gloss_with_features`
- English does not inflect “you” for number, so this is incorrect

### Acceptance Criteria
- Plural “you” renders as:
  - "you" (unchanged)
- No occurrences of “yous” appear in translator output
- Plural handling for nouns remains unchanged
- Known-bad tests expecting “yous” are updated as needed
- No regression in other morphology behavior

### Implementation Notes
- Replace:
  ```python
  if gloss == "you" and "pron" in pos:
      return "yous"
  ```
  with
  ```python
  if gloss == "you" and "pron" in pos:
    return "you"
  ```


- Keep plural logic intact for all other words
- Do NOT attempt to distinguish singular vs plural “you”

#### Out of Scope
- Dialect-specific plural forms (“you all”, “y’all”, etc.)
- Structure extraction fixes for plural “you”


---

# 🧪 Testing Strategy

## Required
- Unit tests for:
  - plural normalization
  - gerund detection
- Edge case coverage:
  - false plural matches (`an` vs `anz`)
  - unknown `!ng` forms
- Ensure:
  - existing tests remain green
  - no new invariant failures

## Explicitly NOT required
- No new full-pipeline behavior tests
- No grammar correctness improvements

---

# ⚠️ Risks & Guardrails

## Risks
- Overfitting plural rules to dictionary
- Accidentally introducing phonetic logic
- Breaking token alignment assumptions

## Guardrails
- Keep rules **form-based only**
- Do NOT modify grammar pipeline
- Do NOT attempt to “fix” English output

---

# ✅ Definition of Done

- All four stories completed
- Tests passing (including `known_bad`)
- No increase in invariant failures
- No regressions in translation output
- Morphology behavior is:
  - predictable
  - test-covered
  - documented

---

# 👥 Suggested Work Split

If working in parallel:

- **Person A**
  - Story 1 (Plural normalization)
  - Story 4 (Plural "you" normalization)
  - Tests for plural edge cases

- **Person B**
  - Story 2 (Gerunds)
  - Story 3 (Contract + docs)

---

# 🧠 Sprint Outcome

After this sprint, the system should:
- correctly recognize plural and gerund forms
- rely less on dictionary duplication
- have a stable foundation for expanding morphology in later sprints
