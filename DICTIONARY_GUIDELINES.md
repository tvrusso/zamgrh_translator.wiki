# Zamgrh Dictionary Contribution Guidelines

## Purpose

This document defines the rules and conventions for maintaining the Zamgrh dictionary.

Goals:
- Ensure consistency and clarity across entries
- Prevent schema drift and ambiguity
- Keep the dictionary minimal and scalable
- Support the translation pipeline without ad hoc fixes

---

## 1. Canonical Schema

All dictionary entries MUST conform to the following structure:
```json
{
  "word": "string",
  "pos": ["list", "of", "pos"],
  "english": [
    { "gloss": "string" }
  ],

  "phonetic": { ... },        // optional
  "examples": [ ... ],        // optional
  "usage": { ... },           // optional
  "notes": "string",          // optional
  "source": "string",         // recommended
  "confidence": 0.0           // recommended
}
```

### Rules

- `word`: required, unique string
- `pos`: required, ALWAYS a list (even if one item)
- `english`: required, ALWAYS a list of objects with "gloss"
- No scalar shortcuts (e.g., `"pos": "noun"` is invalid)

---

## 2. Part-of-Speech (POS) Conventions

### Allowed POS Tags

Use only standardized tags:
- noun
- verb
- aux
- adj
- adv
- pron
- det

### Rules

- POS must reflect actual grammatical behavior, not just meaning
- Multiple POS values allowed ONLY if truly valid
- Avoid over-tagging

### Examples

Good:
```json
{
  "pos": ["verb", "aux"]
}
```

Bad:
```json
{
  "pos": ["verb", "noun", "adj"]
}
```
---

## 3. English Gloss Rules

### General Principles

- Each gloss should represent a single clear meaning
- Prefer canonical meaning only
- Avoid encoding ambiguity in the dictionary

### Rules

- Do NOT include multiple unrelated meanings in one entry
- Do NOT rely on gloss ordering or weights for correctness
- If ambiguity exists in usage, handle it in the pipeline or document it in notes

### Justifications for rules

#### Canonical-first rule (current phase):
The dictionary should store a single canonical gloss per entry to
ensure consistency and reduce ambiguity during early development.

#### Future evolution:
Support for multiple senses (e.g., observed usage, dialect variants)
may be added in later milestones once the morphology and
disambiguation systems are mature.

### Example

Good:
```json
{
  "english": [{ "gloss": "help" }]
}
```

Bad:
```json
{
  "english": [
    { "gloss": "help" },
    { "gloss": "have" }
  ]
}
```

Instead:
- Keep canonical meaning
- Add note explaining observed usage

---

## 4. Source Field

Every entry SHOULD include a `source` field.

Allowed values:
- canon — official or agreed canonical meaning
- observed_variant — seen in usage but not canonical
- group_standard — commonly used within this project

### Rules

- Prefer `canon` whenever possible
- Use `observed_variant` for dialect or approximation forms
- Do not mix canonical and non-canonical meanings in one entry

---

## 5. Notes Field

Use `notes` to capture:
- Known ambiguity
- Non-canonical usage
- Historical or contextual explanations

Example:
```json
{
  "notes": "Often used as 'have' in observed speech, but canonically means 'help'"
}
```

---

## 6. Synonyms

### Rules

- Use "synonyms" ONLY when meanings are truly equivalent
- Synonyms must be mutually linked

Example:
```json
{
  "synonyms": ["ganna"]
}
```

Do NOT:
- Use synonyms for loosely related meanings
- Use synonyms when meanings differ even slightly

---

## 7. Morphology Policy

### Core Rule

Morphology is handled in code, NOT duplicated in the dictionary.

### Implications

- Do NOT store both singular and plural forms
- Do NOT duplicate entries for tense or inflection

Good:
- bra!n only → plural handled by normalize_morphology

Bad:
- bra!n and bra!nz both present

### Exception

- Include variants only if they are not predictable via rules

---

## 8. Variants and Non-Canonical Forms

### Rules

- Include only if:
  - They are commonly observed
  - They cannot be derived by morphology rules

- Mark clearly:
  - source: observed_variant

- Avoid duplicating canonical meaning unless necessary

---

## 9. Adding New Words

Before adding a new entry:

### Checklist

- [ ] Is this a **true lexical item** (not morphology)?
- [ ] Is this word already representable via morphology?
- [ ] Is this a variant of an existing word?
- [ ] Does it introduce ambiguity?
- [ ] Does it require pipeline support?

### Required Steps

1. Add dictionary entry following schema
2. Add or update tests
3. Run:
   - validator
   - audit script
4. Confirm:
   - no schema violations
   - no unintended gloss conflicts

### 🧠 Core Principle
The dictionary should contain **lexical items (words with independent
meaning)** — **not morphological variants or inflected forms.**

---

### ✅ Add a word if it is:
- A **distinct semantic unit**
  - e.g. `zambah` → “zombie”
  - e.g. `arrh` → “all”
- **Not predictable** from another word via morphology
- Used consistently with the same meaning across corpus examples

---

### ❌ Do NOT add a word if it is:

#### 1. A morphological variant
- Possessives:
  - ❌ `gaarh` (“your”) → derive from `gaa`
- Plurals:
  - ❌ forms equivalent to “zombies” → derive from `zambah`
- Verb inflections:
  - ❌ tense/aspect variants if rule-based

---

#### 2. A compositional phrase disguised as a word
- If meaning can be built via pipeline or grammar rules

---

#### 3. A noisy / misinterpreted corpus artifact
- If meaning is unclear or inconsistent
- If gloss was inferred incorrectly from context

---

### ⚠️ When unsure:
Ask:
“Can this be generated by morphology later?”

- Yes → do NOT add
- No → add to dictionary

---

### 🧪 Testing Guidance
- Core vocabulary → must be tested
- Extended vocabulary → sampled
- Morphological forms → tested in **pipeline**, not dictionary

---

### 🧱 Architectural Rule
- **Dictionary = meaning**
- **Morphology = form**
- **Pipeline = grammar/repair**

Never mix these layers.

---

## 10. Testing Expectations

- Every meaningful entry SHOULD be exercised by tests eventually
- Tests should NOT rely on:
  - incorrect English
  - missing morphology
  - accidental ambiguity

---

## 11. Validation & Guardrails

The following must be enforced by validate_dictionary.py:

### Required

- Schema correctness
- pos is a list
- english is a list of {gloss}

### Recommended (Lint-Level)

Warn on:
- multiple unrelated glosses
- unused entries
- unexplained gloss clusters
- inconsistent POS usage

---

## 12. Guiding Principles

When in doubt:

1. Prefer clarity over completeness  
2. Prefer canonical over observed  
3. Prefer code over data duplication  
4. Prefer notes over ambiguity  
5. Prefer fewer entries with strong rules  

---

## 13. Known Deferred Areas (Backlog)

These are intentionally not solved here:

- Dialect handling (e.g., "hab" as "have")
- Advanced morphology (tense, gerunds, etc.)
- Semantic conflict resolution
- Synonym completeness

---

## Summary

A good dictionary entry is:

- Structurally valid
- Canonically grounded
- Minimally ambiguous
- Supported by tests
- Consistent with morphology rules


## 📘 Dictionary Entry Guidelines (Draft)

### 🧠 Core Principle
The dictionary should contain **lexical items (words with independent
meaning)** — **not morphological variants or inflected forms.**

---

### ✅ Add a word if it is:
- A **distinct semantic unit**
  - e.g. `zambah` → “zombie”
  - e.g. `arrh` → “all”
- **Not predictable** from another word via morphology
- Used consistently with the same meaning across corpus examples

---

### ❌ Do NOT add a word if it is:

#### 1. A morphological variant
- Possessives:
  - ❌ `gaarh` (“your”) → derive from `gaa`
- Plurals:
  - ❌ forms equivalent to “zombies” → derive from `zambah`
- Verb inflections:
  - ❌ tense/aspect variants if rule-based

---

#### 2. A compositional phrase disguised as a word
- If meaning can be built via pipeline or grammar rules

---

#### 3. A noisy / misinterpreted corpus artifact
- If meaning is unclear or inconsistent
- If gloss was inferred incorrectly from context

---

### ⚠️ When unsure:
Ask:
“Can this be generated by morphology later?”

- Yes → do NOT add
- No → add to dictionary

---

### 🧪 Testing Guidance
- Core vocabulary → must be tested
- Extended vocabulary → sampled
- Morphological forms → tested in **pipeline**, not dictionary

---

### 🧱 Architectural Rule
- **Dictionary = meaning**
- **Morphology = form**
- **Pipeline = grammar/repair**

Never mix these layers.
