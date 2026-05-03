Here’s a milestone-based plan aligned with your goals and the longer-term arc:

---

MILESTONE 1 — Grammar Engine Stability (CURRENT FOCUS)
Goal: Lock down correctness of Zamgrh → English core

- Expand unit tests to ALL pipeline stages:
  - fix_pronouns
  - fix_determiners
  - fix_prepositions
  - insert_copula
  - etc.
- Eliminate known edge-case regressions
- Standardize pipeline behavior (clear contracts per step)

Deliverable:
- Fully tested, stable grammar pipeline
- Confidence that changes don’t introduce regressions

---

MILESTONE 2 — Dictionary Normalization & Coverage
Goal: Make dictionary consistent and scalable

- Remove redundant entries (plural duplicates, variants)
- Standardize fields:
  - pos
  - phonetic
  - usage
  - confidence
- Ensure all test vocabulary is actually represented
- Define dictionary contribution guidelines

Deliverable:
- Clean, consistent dictionary
- Reduced reliance on ad hoc fixes in pipeline

---

MILESTONE 3 — Morphology System
Goal: Reduce dictionary dependency via rules

- Expand normalize_morphology:
  - plural ↔ singular
  - gerunds (-ing)
  - simple verb forms
- Ensure morphology integrates cleanly with lookup

Deliverable:
- Smaller dictionary, broader coverage
- Known words recognized across forms

---

MILESTONE 4 — Unknown Word Handling
Goal: Graceful degradation (major capability unlock)

- Implement fuzzy matching (edit distance / variants)
- Implement phonetic matching:
  - leverage dictionary phonetic fields
  - integrate external pronunciation reference
- Define fallback strategy:
  - pass-through vs marked unknown

Deliverable:
- System produces usable output even with unknown words

---

Milestone 4+ feature: morphological decomposition / compositional
semantics

---

MILESTONE 5 — Structural Robustness
Goal: Improve grammatical reasoning

- Strengthen subject detection:
  - coordination ("and")
  - prepositional phrases ("of")
- Reduce reliance on linear heuristics where brittle
- Introduce lightweight structural representation if needed

Deliverable:
- Fewer special-case hacks
- More consistent agreement behavior

---

MILESTONE 6 — Bidirectional Translation (English → Zamgrh)
Goal: Complete the core vision

- Define constraints for acceptable English input
- Implement reverse mapping using:
  - dictionary
  - morphology rules
- Add simplification step (reduce English → Zamgrh-friendly form)

Deliverable:
- Functional round-trip translation
- Intent preserved across transformations

---

MILESTONE 7 — Expressiveness & Variation
Goal: Move beyond “correct” to “natural”

- Use:
  - gloss weights
  - usage/tone
  - confidence
- Support multiple translation candidates

Deliverable:
- More natural, varied outputs
- Foundation for stylistic control

---

MILESTONE 8 — Tooling & Maintainability
Goal: Make the system sustainable

- Dictionary validation/linting tools
- Improved debug tracing (pipeline introspection)
- Enhance wiki/export tooling

Deliverable:
- Easier to extend, debug, and collaborate on

---

Suggested immediate next milestone:
→ Finish MILESTONE 1 before expanding features

Rationale:
You’ve just done a major refactor (agreement rules). Locking that in
with broad test coverage will prevent future pain as complexity grows.
