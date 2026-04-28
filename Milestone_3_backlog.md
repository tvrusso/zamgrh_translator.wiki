# Backlog

---

# 🧠 Architectural / Directional

## Token-First Pipeline Completion
- Words should become derived, not primary
- Move toward token-only pipeline

## Token Alignment Issues
- Pipeline steps can insert/remove/merge words
- Must maintain 1:1 token:word alignment
- Requires:
  - token insertion (copula, etc.)
  - token merging (e.g. `simplify_subject`)
  - token deletion (`dedupe_function_words`)

---

# 🧪 Test Harness & Infrastructure

## Test Harness vs Real Morphology Gap
- build_tokens_from_words is a partial simulation
- Does not fully replicate normalize_morphology
- Decision:
  - Keep lightweight
  - Do NOT replicate full pipeline in tests

## Pipeline Unit Tests and Token Support
- Historically relied on fallback behavior
- Now partially fixed, but still not fully token-native

---

# 🧠 Core NLP / Grammar Limitations

## Subject Detection Robustness
- Sensitive to:
  - missing POS
  - missing morphology
  - intervening adverbs ("not", "together")
- Sometimes selects wrong subject
- Needs focused rewrite

## Unknown Words Without Morphology
- Behavior inconsistent:
  - sometimes treated plural
  - sometimes singular
- Currently falls back to detect_subject heuristics
- Decision:
  - Do NOT infer number without morphology
  - Fix in detect_subject later

## Fallback POS Lookup Inconsistency
- System mixes:
  - token POS
  - eng_lookup POS
- Can produce mismatches for derived/unknown forms
- Decision:
  - Leave for now
  - Revisit consistency later

## Gerund Subject Handling ("eating brains")
- Works in real pipeline
- Fragile in simplified/test contexts
- Depends heavily on morphology + POS quality
- Decision:
  - Accept current behavior
  - No deeper fix yet

---

# ⚙️ Grammar Pipeline Issues

## Article Handling
- Incorrect: “give an me apple”
- Missing: “make report” → “make a report”

## Pronoun Issues
- Possessive vs subject confusion
- Object pronoun errors

## Sentence Structure
- Word order issues
- Complex sentence handling weak

## Negation Handling
- Over-simplistic replacements (“not” → “do not”)
- Ignores agreement (“does not”)
- Does not respect Zamgrh negation morphology (na-)

---

# 🧾 Translation Quality

## Multi-Clause Handling
- Weak parsing of complex sentences

## Punctuation Loss
- Meaning lost when punctuation removed
- Affects subject detection downstream

## Gloss Selection
- Too rigid (first/highest weight)
- No contextual disambiguation

## Repetition Handling
- Not all duplicates collapse properly

---

# 🔊 Morphology (Future Work)

## English Rendering Improvements
- spelling rules:
  - make → making
  - run → running

## Zamgrh Morphology Improvements
- consonant doubling rules

## Phonetic Morphology (Milestone 4)
- pronunciation-based pluralization

---

# 📚 Dictionary & Data Quality

## Possessive Pronoun "your"
- gaar / gaarh usage unclear
- not in canon but common

## Dictionary Entry Review: "razbarh"
- Likely incorrect or inconsistent
- Needs audit

---

# 🎯 Translation Behavior

## Preferred Word Behavior (EN → Zamgrh)
- Define effect of `preferred`
- Ensure deterministic selection

## Dialect Handling
- Map observed → canonical forms

## Metadata Utilization
- Use source / confidence for weighting

---

# 🧾 UX / Output

## Formatting Issues
- Capitalization inconsistent
- Over-aggressive normalization

## Output Improvements
- Audit verbosity
- Formatting modes

---

# 🧠 Historical / Directional Notes

- “Canon” is reference, not truth
- `source` will support:
  - dialects
  - weighting
  - translation modes

---

# ✅ Recently Fixed (Keep for reference, optional to prune)

- Removed `prev_pos` / `prev2_pos`
- Token-first agreement logic
- Copula handling improvements
- Morphology-aware test tokens (partial)
- Override semantics fixed (replace vs merge)
- Unknown plural agreement improvements
- Copula insertion with participles
- Subject detection vs gerund (partial fix)
