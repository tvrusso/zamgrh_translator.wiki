💬 Suggested order

 -   Sprint 1 (coverage)
 -   Sprint 4 (regression safety)
 -   Sprint 2 (edge cases)
 -   Sprint 3 (contracts)
 -   Sprint 5 (dictionary alignment)
 -   Sprint 6 (optional polish)

🧩 Sprint 1 — Test Coverage Expansion (Foundation)

Goal: Every pipeline step has at least basic unit tests

Tasks:
 -  Add unit tests for:

    - fix_pronouns
    - fix_determiners
    - fix_prepositions
    - insert_copula
    - insert_articles
    -  dedupe_function_words
    - fix_am_progressive

 -  Define simple “contract tests” for each step:
    - input → expected output

    Ensure tests are isolated (don’t depend on other steps)

Done when:

  - Every pipeline step has tests
  - No step is “untested black box”

🧩 Sprint 2 — Edge Case Hardening

Goal: Eliminate fragile or surprising behavior

Tasks:

 -  Add tests for:
      - empty input
      - single-word inputs
      - repeated words
      - weird ordering (“zombie the eats”)

 -   Add tests for:
      -  multiple clauses
      -  chained conjunctions

 -   Fix any failures uncovered

Done when:

   - No obvious edge case breaks grammar
   - Pipeline behaves predictably on malformed input

🧩 Sprint 3 — Pipeline Contracts & Invariants

Goal: Make each step’s responsibility explicit

Tasks:
 -   Document each pipeline step:
     -   what it expects
     -   what it guarantees

 -   Add assertions or checks where useful:
     -   e.g., no step should introduce invalid tokens

 -   Ensure steps don’t “fight” each other (no oscillations)

Done when:

   - You can explain each step in 1–2 sentences
   - No mysterious interactions between steps

🧩 Sprint 4 — Regression Safety Net

Goal: Lock in current behavior

Tasks:
  - Expand integration tests:
      -  more Zamgrh → English cases
      -  include “weird but valid” inputs

  -  Add regression tests for:
      -  bugs you already fixed (agreement, copula, etc.)

    Ensure test output includes full pipeline trace (optional but useful)

Done when:

   - Any future regression is immediately caught
   - You feel safe refactoring again

🧩 Sprint 5 — Dictionary Alignment (Light Pass)

Goal: Ensure tests and dictionary agree

Tasks:
   - Audit test vocabulary:
     -   ensure words used in tests exist in dictionary

   - Remove or replace problematic test cases

   - Add minimal missing entries if needed (not a full cleanup yet)

Done when:
   - No test fails due to missing POS data
   - Failures reflect logic, not data gaps

🧭 Optional Sprint 6 — Debug Trace Polish

Goal: Make debugging fast and pleasant

Tasks:
  -  Standardize debug output format
  -  Add optional verbosity levels
  -  Ensure each step logs:
     -   input
     -   output
     -   key decisions (like subject detection)

Done when:

 -  You can diagnose any failure quickly from logs

🧠 Overall Outcome of Milestone 1

After these sprints, you’ll have:

 -   A fully test-covered pipeline
 -   Predictable, stable behavior
 -   A system that’s safe to extend


If you follow this, you’ll come out of Milestone 1 with something that feels rock solid — and that makes everything in later milestones much easier.Milestone 1:
