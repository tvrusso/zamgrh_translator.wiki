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
