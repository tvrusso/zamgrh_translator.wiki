Here’s a sketch of the longer-term development arc, broken into phases so you can see how things build on each other:

---

PHASE 1 — Solidify Core Translation (you are here)
Goal: Reliable, deterministic Zamgrh → simple English

- Stabilize grammar pipeline (agreement, copula, auxiliaries, etc.)
- Expand unit tests across ALL pipeline steps (not just verb agreement)
- Clean up dictionary inconsistencies (POS coverage, duplicates, fields)
- Ensure all transformations are traceable and debuggable

Exit criteria:
- High pass rate on integration tests
- Minimal regressions when modifying pipeline rules

---

PHASE 2 — Lexical & Morphological Intelligence
Goal: Handle more words without bloating dictionary

- Implement normalize_morphology more fully:
  - plural → singular
  - gerunds (-ing)
  - basic verb normalization
- Reduce need for duplicate dictionary entries
- Introduce confidence-aware lookup (start using that field meaningfully)

Exit criteria:
- Smaller, cleaner dictionary
- More sentences handled without adding entries

---

PHASE 3 — Unknown Word Handling (your success criterion #3)
Goal: Graceful degradation

- Fuzzy matching (edit distance, variants)
- Phonetic matching:
  - use dictionary phonetic fields
  - integrate external resource (e.g., CMU dict)
- Fallback behavior:
  - pass-through or mark unknown tokens

Exit criteria:
- Unknown inputs still produce readable output
- System “fails soft” instead of breaking grammar

---

PHASE 4 — Structural Understanding
Goal: Move beyond linear heuristics

- Improve subject detection:
  - coordination ("and")
  - prepositional phrases ("of")
  - embedded clauses (lightweight)
- Introduce lightweight parse structures (not full NLP, but more than scanning)

Exit criteria:
- Fewer edge-case hacks
- More generalizable grammar behavior

---

PHASE 5 — English → Zamgrh Generation
Goal: Bidirectional system

- Define reverse grammar constraints:
  - simplify English input to “Zamgrh-compatible”
- Reuse:
  - dictionary (reverse mapping)
  - morphology rules
- Introduce stylistic rules for “plausible Zamgrh”

Exit criteria:
- Round-trip works reasonably:
  English → Zamgrh → English ≈ original intent

---

PHASE 6 — Style, Tone, and Variation
Goal: Make output feel “alive”

- Use dictionary fields:
  - usage (tone)
  - confidence
- Add variation:
  - multiple valid translations
  - weighted choices

Exit criteria:
- Output is not just correct, but expressive

---

PHASE 7 — Tooling & UX
Goal: Make the system usable and extensible

- Dictionary tooling:
  - validation
  - linting
  - visualization (your wiki generator fits here)
- Debug tooling:
  - pipeline tracing UI/logging improvements
- Possibly lightweight CLI or interface

Exit criteria:
- Easy to extend dictionary and rules safely

---

Key Design Principle Across ALL Phases:
- Stay rule-based, deterministic, and debuggable
- Prefer small, composable steps over “magic” behavior

---

If you want a natural next step after your current milestone:

NEXT STEP:
Expand unit test coverage to ALL pipeline steps before adding new features.

Why:
- Locks in your current gains
- Prevents regressions as complexity grows
- Gives you confidence to move into Phase 2
