Milestone 1: “Reliable Zamgrh → Simple English Translator”

Sprint 1: Dictionary Stabilization
- Audit dictionary for missing POS (esp. nouns/verbs needed for tests)
- Remove redundant plural entries (lean on morphology instead)
- Normalize fields (source, phonetic, usage, confidence)
- Add a small “core vocabulary” set required for all tests

Sprint 2: Morphology Expansion
- Extend normalize_morphology:
  - plural ↔ singular handling
  - gerund (“-ing”) recognition
  - simple past normalization (optional but helpful)
- Ensure morphology feeds into POS detection cleanly
- Add unit tests for morphology rules

Sprint 3: Subject Detection Hardening
- Finalize find_subject_head behavior:
  - handle “of” phrases robustly
  - ignore gerund clauses correctly
  - improve handling of prepositional phrases
- Strengthen compound subject detection (and/or logic)
- Add targeted unit tests for tricky subject patterns

Sprint 4: Verb & Copula System Completion
- Solidify verb inflection (regular verbs)
- Finalize copula handling (early + late stages)
- Ensure agreement works with:
  - compound subjects
  - edge pronouns (“I”, “you”)
- Add comprehensive unit tests for verb agreement

Sprint 5: Unknown Word Handling (Graceful Degradation)
- Implement fuzzy matching (edit distance / simple heuristics)
- Add phonetic matching fallback (using dictionary phonetics)
- Define clear fallback behavior:
  - pass-through vs tagged unknowns
- Add tests for unknown/near-match inputs

Sprint 6: Pipeline Test Coverage Expansion
- Add unit tests for ALL pipeline stages:
  - fix_determiners
  - fix_prepositions
  - insert_copula
  - etc.
- Expand integration test corpus
- Add “bad Zamgrh” / noisy input tests

Sprint 7: Debuggability & Traceability
- Standardize debug output format across pipeline
- Add optional “trace mode” for full transformation logging
- Ensure every rule is inspectable and deterministic

Sprint 8: Round-Trip Foundation (English → Zamgrh, Minimal)
- Implement a minimal reverse pipeline:
  - basic SVO → Zamgrh word order
  - dictionary lookup (English → Zamgrh)
- Validate round-trip intent preservation on simple sentences
