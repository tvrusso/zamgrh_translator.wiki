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

### CLOSED as complete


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

### CLOSED AS COMPLETE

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


# 🚀 Sprint 2

Sprint 2 should consist of stories 5, 6, and 9 in that order.

7 and 8 should be held for later.

---

## 🟦 Story 5 — Morphology: Safe Plural Recognition Expansion

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/16

### CLOSED AS COMPLETE

### Goal

Expand plural normalization coverage without introducing false positives.

### User Story

**As a translator**
**I want** plural forms to be recognized more reliably
**So that** dictionary entries do not need redundant plural variants

### Acceptance Criteria
   - Existing behavior preserved:
      - zambahz → zambah
   - Additional safe plural cases handled (based on pattern rules)
   - Still does NOT misclassify:
      -  "anz" as plural of "an"
   - Unknown plurals still handled gracefully:
      -  flarghz → base: flargh, number: plural
   - No regressions in translation output

###Test Additions
#### ➕ lexical

Add single-word normalization coverage:
```python
('abbarz', 'Apples'),       # This test is already in lexicon_expansion, don't add it again!
('flarghz', '[flarghz]'),
```

#### ➕ robustness

Edge-case safety:
```python
('anz', 'End'),
('maz', 'Must'),     # Already in lexical
('haz', 'Have'),     # Already in lexical
```
#### ➕ interactions

Plural in context:
```python
('abbarz barg', 'Apples eat'),
```

---

## 🟩 Story 6 — Morphology: Normalize -z Verb Variants

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/18

### CLOSED AS COMPLETE

### Goal

Handle optional verb “-z” endings as morphological noise, not true plurality.
User Story

**As a translator**
**I want** verbs ending in z to normalize to their base form
**So that** stylistic variants don’t break lookup

### Acceptance Criteria
  -  bargz → barg (no plural feature)
  -  Does NOT mark verb as plural noun
  -  Works for:
     - known verbs
     - unknown verbs

  -  Does not interfere with true plural nouns

### Test Additions
#### ➕ lexical
```python
('bargz', 'Eat'),
```

#### ➕ grammar
```python
('mah zambah bargz bra!nz', 'I eat brains'), # this test already exists
```

#### ➕ robustness
```python
('bargz zambah', 'Eat zombie'),
```

###  ⚠️ This change introduces ambiguity between plural nouns and verb forms ending in “z”.

Implementation must ensure:

  - Known nouns retain plural behavior
  - Known verbs normalize without gaining plural features
  - Unknown words are handled conservatively

### Watch these tests
#### 🔴 HIGH RISK (behavior will likely change)

These currently rely on z being treated as plural or just passed through:
In grammar
```python
('mah zambah bargz bra!nz', 'I eat brains')
('zambah bargz bra!nz', 'Zombie eats brains')
```

👉 Risk:
  - If you normalize bargz → barg correctly, these should still pass
  - BUT if plural logic interferes, you could get:
    -   wrong agreement
    -   or lose verb entirely

#### 🟠 MEDIUM RISK (noun vs verb ambiguity)

These involve nearby plural logic and could get misclassified:
In robustness
```python
('bra!nz zambah bargz', 'Brains zombie eat')
```

👉 Risk:

 -  bargz might get treated as plural noun instead of verb
 -  Could produce something like:
 -      “Brains zombie eats” (incorrect shift)

Also in grammar
```python
('zambahz barg bra!nz', 'Zombies eat brains')
```

👉 Why this matters:

 -  This is your control case
 -  If Story 6 breaks plural detection, this will regress

#### 🟡 LOW-MEDIUM RISK (interaction with auxiliaries)
In interactions
```python
('mah zambah haz barg bra!nz', 'I have eat brains')
('mah zambah maz barg bra!nz', 'I must eat brains')
```

👉 Risk:

 - If your -z rule gets too aggressive, it might:
   -    touch nearby tokens incorrectly
   -    or interfere with lookup assumptions

#### 🟡 LOW RISK (but worth watching)
In robustness
```python
('maz maz', 'Must')
('maz maz maz barg bra!nz', 'Must eat brains')
```

👉 Why:

  - If you generalize z stripping too broadly, you might:
    -   accidentally normalize words that shouldn’t be touched

### 🟢 SHOULD ADD (targeted regression tests)

These are missing but will protect Story 6:

Add to lexical
```python
('bargz', 'Eat'),
```

Add to robustness
```python
('bargz zambah', 'Eat zombie'),
('bargz bargz', 'Eat eat'),
```

Add to interactions
```python
('mah zambah bargz', 'I eat'),
```

### 🧠 Core Failure Modes to Watch

When you implement Story 6, failures will almost always fall into one of these:
1. ❌ Verb mistaken for plural noun
   - bargz → treated like zambahz
   - Symptom: wrong agreement or gloss

2. ❌ Plural nouns broken by new rule
   - zambahz stops being plural
   - Symptom: “zombie eat” instead of “zombies eat”

3. ❌ Over-normalization
   - stripping z from things that shouldn’t be touched
   - especially short or unknown words

---

## 🟫 Story 9 — Morphology: Unknown Word Morphology Preservation

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/17

### CLOSED AS COMPLETE

### Goal

Ensure morphology doesn’t destroy unknown tokens.

### User Story

**As a translator**
**I want** unknown words to retain recognizable structure
**So that** output remains interpretable

### Acceptance Criteria

   - Unknown words:
     -   preserve bracket format [word]
   - Morphology does NOT over-normalize:
     -   flarghz → [flarghz] (not [flargh] unless explicitly intended)
   - Suffix stripping is conservative for unknowns

### Test Additions
#### ➕ lexical
```python
('flarghz', '[flarghz]'),
('flargh!ng', '[flargh!ng]'),
```

#### ➕ robustness

```python
('flargh!ng zambah', '[flargh!ng] zombie'),
('flarghz barg', '[flarghz] eat'),
```

---

# Stories for later

## 🟨 Story 7 — Morphology: Multi-Suffix Handling (!ng + plural)

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/19

### CLOSED AS COMPLETE

### Goal

Support stacking morphology rules in a predictable order.

### User Story

**As a translator**
**I want** words with multiple suffixes to normalize correctly
**So that** complex forms don’t break translation
### Acceptance Criteria

   - Handles combinations like:
     -   barg!ngz → barg + {form: ing, number: plural}
   - Order is deterministic:
     -   strip !ng first, then plural (or clearly defined alternative)
   - Unknown words still handled safely

### Test Additions
#### ➕ lexical
```python
('barg!ngz', 'Eating'),
```

#### ➕ robustness
```python
('flargh!ngz', '[flargh!ngz]'),
```

#### ➕ interactions
```python
('barg!ngz zambahz', 'Eating zombies'),
```

---

## 🟪 Story 8 — Morphology: Feature Consistency Guarantees

### github issue https://github.com/tvrusso/zamgrh_translator/issues/20

### Goal

Ensure morphology outputs are internally consistent and predictable.

### User Story

**As a developer**
**I want** morphology features to be consistent across all inputs
**So that** downstream pipeline logic behaves reliably

### Acceptance Criteria
  -  Every normalized word returns:
     -   base (string)
     -   features (dict)
  -  Features are consistent:
     -   no conflicting states (e.g. plural + singular)
  -  Unknown words still return valid structure
  -  No silent failures

### Test Additions

(Indirect validation via behavior—no direct unit tests here since you're E2E-focused)
#### ➕ robustness

Add cases that previously broke structure:
```python
('flargh', '[flargh]'),
('flarghz', '[flarghz]'),
('flargh!ng', '[flargh!ng]'),
```

#### ➕ stress
```python
('flarghz barg!ng bra!nz', '[flarghz] eating brains'),

```

## 🟪 Story 10 — Morphology: Feature Model Refactor

### github issue https://github.com/tvrusso/zamgrh_translator/issues/21

### CLOSED as complete

### Goal

A morphology layer that is more cleanly separated from the grammar pipeline and which makes it clear what it does and does not detect

**As a**  developer  
**I want** the morphology layer to identify surface features, not interpret the underlying meanings
**so that** downstream grammar pipelines can make appropriate decisions without upstream presumptions

## Implementation notes
- We will do away with "number": "plural"
- We will make the "form" item in the features dictionary a list 
  - list may contain "ing" and "s" values signifying that we found "-!ng" or "-z" suffixes
  - we will support ["ing"], ["s"], and ["ing","s"] values for "form"
  - the feature validator will be updated to accept this
  - the gloss renderer will be updated to accept this with no changes
    in behavior yet

## 🟪 Story 11 — Gloss rendering:  compositional features

### Github issue https://github.com/tvrusso/zamgrh_translator/issues/22

### CLOSED as complete

### Goal

Render both "ing" and "s" suffixes when they stack rather than just
stopping after the plural.

### User story
**As a** user
**I want** zamgrh words with both "!ng" and "z" suffixes to render
into English with "ing" and "s" stacked properly
**so that** words such as "barg!ngz" render as "eatings" rather than
"eats"

### implementation notes
- consume new "form" list
- support stacking (ing + s)
- preserve existing special cases (you etc.)

