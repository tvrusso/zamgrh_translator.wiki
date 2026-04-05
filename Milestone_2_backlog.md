# 📌 Sprint 1 Backlog — Dictionary Audit Expansion (Follow-ons)

## 🔴 High Priority (Next Sprint Candidates)

### 1. Dictionary Normalization Framework
- Define how to represent intentional synonyms:
  - Use existing `synonyms` field consistently
  - Introduce `preferred: true` for canonical forms
- Reduce duplicate gloss ambiguity by linking entries instead of duplicating meaning

### 2. Gloss Deduplication Strategy
- Decide policy:
  - Allow duplicates only if explicitly marked as synonyms
- Update validator to:
  - Suppress warnings when synonym relationship is declared
  - Escalate warnings when duplicates are unstructured

---

## 🟡 Medium Priority (Quality Improvements)

### 3. Validator Enhancements
- Add synonym-awareness:
  - If two words share gloss AND list each other as synonyms → no warning
- Improve invalid word detection:
  - Current character validation is good, but could:
    - Suggest closest valid form (optional)
- Add optional strict mode:
  - Fail on warnings (for CI use later)

### 4. Audit Script Improvements
- Add verbosity levels:
  - `--quiet`: only structural issues
  - `--full`: include coverage + lexical signals
- Add summary counts per section:
  - e.g., “7 missing English POS tokens”

---

## 🟢 Low Priority (Future Scaling)

### 5. Coverage Signal Refinement
- Current issue:
  - Large dictionaries will make “unused entries” noisy
- Improvements:
  - Only flag:
    - High-confidence unused entries
    - `preferred: true` entries not used in tests
  - Add threshold-based reporting (e.g., top N unused)

### 6. Test Coverage Strategy
- Define expectations:
  - Not all words must be tested
- Introduce:
  - “core vocabulary” that must be covered
  - optional tagging in dictionary (e.g., `"core": true`)

---

## 🔵 Nice-to-Have / Design Direction

### 7. Dictionary Metadata Utilization
- Begin using existing schema fields:
  - `source` (canon vs inferred vs observed)
  - `confidence`
- Use in:
  - Translation prioritization
  - Future filtering logic

### 8. Output UX Improvements
- Collapse long lists:
  - Show first N + “(+X more)”
- Align formatting across scripts:
  - `validate_dictionary.py`
  - `audit_dictionary_vs_tests.py`

---

## 🧠 Observations from This Sprint

- Strong separation emerged:
  - **Structural issues** → must fix
  - **Lexical signals** → guide decisions
  - **Coverage data** → informational only
- Validator + audit script now form a solid foundation for:
  - Safe refactoring
  - Dictionary scaling
  - Future automation

---

## ✅ Sprint 1 Achievements (for reference)

- Added duplicate gloss detection
- Added invalid Zamgrh character validation
- Preserved full schema validation
- Extended audit script with:
  - Unused entries detection
  - Gloss coverage tracking
  - Structured output sections
- Reduced output noise (compact formatting)
- Fixed real test issues (“gonna” → “ganna”)

---
## 📦 Backlog — Post Sprint 2 (Schema Standardization)

### 🔧 Validator Improvements
- Suppress duplicate gloss warnings when synonyms are explicitly linked (DONE baseline, extend later)
- Warn on asymmetric synonym relationships (A lists B, but B does not list A)
- Warn if multiple entries in a synonym group have `preferred: true`
- Optionally warn on unknown/unused fields in entries (currently ignored)
- Refine “unused dictionary entries” signal (reduce noise as dictionary grows)

---

### 📚 Dictionary Semantics / Modeling
- Define clear criteria for:
  - True synonyms vs variants vs distinct-but-overlapping words
- Begin systematic annotation of:
  - `synonyms`
  - `preferred`
- Decide how to handle:
  - Partial semantic overlap (e.g., `hab` vs `haz`)
- Document conventions for contributors (when to use synonyms vs separate entries)

---

### 🔄 Normalization Enhancements
- (Optional) Normalize synonym lists:
  - deduplicate
  - sort for consistency
- (Optional) Enforce or suggest symmetry in normalization step (or validator-only)

---

### 🧠 Translation Behavior (Future Integration)
- Define how `preferred` influences:
  - Zamgrh → English (likely none)
  - English → Zamgrh (important)
- Decide:
  - Should translator prefer canonical forms automatically?
- Plan handling of synonym groups in reverse lookup

---

### 🧪 Test Coverage Strategy
- Revisit “all words must appear in tests” assumption
- Define:
  - Minimum coverage expectations
  - Whether some entries can remain untested
- Possibly tag entries as:
  - `core` vs `extended` vocabulary

---

### 📖 Documentation
- Add contributor guidelines:
  - Schema expectations
  - Synonym usage rules
  - Preferred word conventions
- Clarify:
  - “warnings ≠ errors” (semantic vs structural)

---

## 🧭 Priority Guidance

**High (next sprint candidates):**
- Synonym annotation conventions
- Preferred word behavior in translator

**Medium:**
- Validator symmetry checks
- Coverage policy

**Low / Later:**
- Normalizer enhancements
- Unknown field warnings
