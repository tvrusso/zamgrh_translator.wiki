# 📦 Post–Milestone 2 Backlog

## 🧠 Directional Notes
- “Canon” should be treated as **historical reference, not absolute truth**
- The `source` field will later support:
  - translation weighting
  - dialect handling
  - mode-based behavior (strict vs permissive)
- Not immediate work, but should guide future design decisions

---

# ✅ Completed in Milestone 2 (Sprints 6–8)

## 🔴 High Priority
### Synonym System
- Defined rules for:
  - true synonyms vs distinct entries
- Enforced:
  - symmetric relationships
  - single `preferred: true` per group
- Annotated gloss clusters

### Grammar Pipeline Unit Test Coverage
- Added unit tests for all pipeline steps
- Covered:
  - expected transformations
  - edge cases
  - no-op behavior
- Decoupled from known incorrect outputs

---

## 🟡 Medium Priority
### Validator Enhancements
- Added warnings for:
  - asymmetric synonym relationships
  - multiple `preferred: true`
- Optional normalization (dedupe/sort) deferred

### Test Suite Legitimization
- Identified incorrect or awkward outputs
- Moved to `known_bad`
- Documented system limitations

---

## 🟢 Low Priority
### Coverage Strategy Refinement
- Defined:
  - core vs extended vocabulary
- Clarified:
  - tests validate behavior, not dictionary completeness

---

## ❌ Closed / Removed
- Gloss deduplication (replaced by synonym system)
- Dictionary normalization framework (handled via validator + guidelines)
- Multiple gloss warning logic (implemented)
- Schema drift prevention (resolved)
- Plural detection issues (`ma`/`maz`) (resolved)
- Structural validation gaps (resolved)
- “mah” definition and downstream fixes (resolved)

---

# 📌 Deferred Backlog

## 🔴 High Priority
### Preferred Word Behavior (EN → Zamgrh)
- Define effect of `preferred` flag in reverse translation
- Ensure deterministic selection
- **Deferred until English → Zamgrh milestone**

---

## 🟡 Medium Priority
### Audit Signal Refinement
- Distinguish:
  - Zamgrh tokens vs English pipeline tokens
- Ignore English morphology noise
- Improve gloss cluster classification

---

## 🟢 Low Priority
### Dialect Handling
- Map observed usage → canonical forms
- Likely future milestone

### Metadata Utilization
- Use:
  - `source`
  - `confidence`
- For translation prioritization

### Output / UX Improvements
- Audit verbosity modes
- Output formatting improvements

---

# 🆕 New Issues Identified (Sprints 7–8)

## 🧬 Morphology (Milestone 3)

### Plural Handling Limitations ✅ Completed
- Current heuristic:
  - `endswith "z"` → strip and lookup
- Problems:
  - false positives (e.g., `"an"` vs `"anz"`)
  - unreliable dictionary assumptions
- Needs:
  - proper singular ↔ plural normalization

### Gerund Recognition Gap ✅ Completed
- `!ng` forms not recognized
- Example:
  - `"barg!ng zambah"` → should be “eating zombie”
- Currently treated as unknown

### Plural “You” (Deferred) ✅ Completed
- Variants: `gaaz`, `gahz`
- Currently mistranslated as “yous”
- Breaks structure extraction
- Deferred due to complexity and low priority

---

## 🔊 Phonetic Morphology (Milestone 4)
- Examples:
  - `"narz"` → `"narzaz"` (nurse → nurses)
- Based on pronunciation, not spelling
- Explicitly **out of scope for Milestone 3**

---

## 🧪 Auditor Gaps
- Does not detect:
  - plural forms as satisfying singular gloss coverage
  - multi-word gloss usage (e.g., “at the”)
- Does not account for singular/plural equivalence

---

## ⚙️ Grammar Pipeline Issues (Not Milestone 3)

### Article Handling
- Incorrect insertions:
  - “give an me apple”
  - “come a here human”
- Missing articles:
  - “make report” → should be “make a report”

### Pronoun Issues
- Incorrect forms:
  - “I happy group” vs “my happy group”
- Object pronoun errors:
  - “make I happy” vs “make me happy”

### Sentence Structure Problems
- Word order issues
- Missing possessives
- Poor handling of complex sentences

---

## 🧾 Translation Quality Limitations
- Multi-clause sentence handling is weak
- Negation handling is inconsistent
- Gloss selection:
  - overly simplistic (first/highest weight)
- Repetition issues:
  - “bang bang” → “shoot shoot”

---

## 📝 Formatting Issues
- Punctuation not preserved
- Capitalization inconsistent
- Output normalization too aggressive

---

# 🎯 Milestone 3 Focus (For Reference)

## IN SCOPE
- Plural normalization (rule-based)
- Gerund / participle handling (`!ng`)
- Basic verb form normalization
- Clean integration with lookup

## OUT OF SCOPE
- Grammar pipeline fixes
- Pronoun handling
- Article insertion
- Phonetic rules
- Translation quality improvements

---

# 🧠 Summary

- **Milestone 2** delivered a clean, stable foundation
- **Milestone 3** will focus strictly on:
  - rule-based morphology
  - reducing dictionary dependency
- Clear separation maintained between:
  - morphology (M3)
  - grammar/pipeline (later)
  - phonetics (M4)
