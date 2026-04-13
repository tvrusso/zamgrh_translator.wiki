Milestone 1 sprint plan
---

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

🧱 MILESTONE 2 — Dictionary Normalization & Coverage
---

🧩 Sprint 1 — Dictionary Audit Expansion
Goal: Fully understand current dictionary inconsistencies

Tasks:
- Extend validate_dictionary.py:
  - Detect duplicate glosses across entries
  - Detect duplicate Zamgrh forms
  - Flag inconsistent POS formats (e.g., string vs list)
- Extend audit_dictionary_vs_tests.py:
  - Report unused dictionary entries
  - Report English glosses never exercised in tests
- Categorize issues:
  - Structural (schema problems)
  - Lexical (missing/duplicate words)
  - POS inconsistencies

Done when:
- You have a categorized report of all dictionary issues : ✅
- No changes made yet — visibility only : ✅

---

🧩 Sprint 2 — Schema Standardization
Goal: Enforce a single clean dictionary schema

Tasks:
- Define canonical schema:
  - "word": string
  - "pos": list of strings (required)
  - "english": list of { "gloss": str }
  - optional: phonetic, usage, confidence
- Update validate_dictionary.py to enforce:
  - pos is always a list
  - english is always a list of dicts
- Write one-time normalization script:
  - Convert legacy entries to new format
- Fix all schema violations

Done when:
- validate_dictionary.py passes with zero warnings ✅
- All entries conform to schema ✅

---

🧩 Sprint 3 — Duplicate & Variant Cleanup
Goal: Remove redundancy and normalize word forms

Tasks:
- Identify:
  - plural duplicates (e.g., word vs wordz)
  - variant spellings
- Decide normalization rules:
  - base form stored once
  - morphology handled in code (not duplicated in data)
- Remove redundant entries
- Update normalize_morphology if needed

Done when:
- No duplicate semantic entries remain   ✅
- Dictionary size reduced without loss of coverage ✅

---

🧩 Sprint 4 — POS & Gloss Consistency
Goal: Ensure linguistic consistency across entries

Tasks:
- Audit POS usage:
  - standardize tags (noun, verb, adj, etc.)
  - remove inconsistent or unused tags
- Ensure gloss consistency:
  - same Zamgrh word → consistent English meaning
  - avoid conflicting glosses unless intentional
- Add missing POS where required for pipeline correctness

Done when:
- POS tags are consistent across all entries ✅
- No ambiguous or conflicting glosses without intent ✅

---

🧩 Sprint 5 — Test Alignment Pass (Deep)
Goal: Ensure tests and dictionary are perfectly aligned

Tasks:
- Re-run audit_dictionary_vs_tests.py
- For each flagged item:
  - decide: fix test OR fix dictionary
- Eliminate:
  - English tokens with no POS support
  - dictionary gaps affecting tests
- Add minimal entries where needed

Done when:
- Zero audit warnings affecting test correctness ✅
- All test failures reflect logic, not data issues ✅

---

🧩 Sprint 6 — Contribution Guidelines & Guardrails
Goal: Prevent future dictionary drift

Tasks:
- Create DICTIONARY_GUIDELINES.md:
  - schema rules
  - POS conventions
  - how to add new words
- Add validation checks for:
  - new entries violating schema
- (Optional) Add lint-style warnings in validate_dictionary.py

Done when:
- Clear rules exist for future contributions ✅
- New inconsistencies are hard to introduce ✅

---

🧠 Milestone 2 Outcome

After these sprints, you will have:
- A clean, normalized dictionary     ✅
- Consistent POS and gloss structure ✅
- Strong alignment between tests and data ✅
- Reduced need for pipeline “patch logic”  ✅
- A system that scales cleanly with new vocabulary ✅?


--- after sprint 6 was concluded, these candidates for sprints 7-9
were identified:

# 🧩 Proposed Next Sprints

## 🧩 Sprint 7 — Synonyms & Preferred Behavior
**Goal:** Resolve semantic duplication and define canonical output behavior

### Tasks:
- Define and document synonym rules:
  - When words qualify as true synonyms
  - When to keep separate entries vs merge via synonym linkage
- Enforce in validator:
  - Symmetric synonym relationships (A ↔ B)
  - Warn if multiple entries in a synonym group have `preferred: true`
- Review existing gloss clusters:
  - Convert true equivalents into synonym groups
  - Leave semantically distinct entries unlinked
- Define translator behavior:
  - How `preferred: true` affects output (especially English → Zamgrh)
  - Deterministic selection when multiple candidates exist

### Done when:
- Gloss clusters are either:
  - resolved via synonym annotations, OR    ✅
  - explicitly reviewed and accepted        ✅
- Validator enforces synonym consistency rules  ✅
- Translator behavior is predictable and documented  ✅

### Sprint 7 — Next steps for Chris

1. Define synonym rules in DICTIONARY_GUIDELINES.md
2. Review dictionary entries for potential synonym relationships
3. For true synonyms:
   - Add `synonyms` field (ensure symmetry)
   - Mark one as `preferred: true` if appropriate
4. For non-synonyms:
   - Leave separate
   - Optionally refine glosses or add notes
5. For uncertain cases:
   - Add a `reviews.semantic_consistency` entry

DO NOT:
- Modify validator
- Force synonym relationships where unclear

Use validator warnings to guide fixes.

---

## 🧩 Sprint 8 — Pre-Milestone 3 Stabilization

**Goal:**  
Prepare the system for Milestone 3 (Morphology) by stabilizing tests, isolating known issues, and strengthening grammar pipeline reliability.

---

### 🔧 Tasks

#### 1. Formalize Known-Bad Behavior: ✅
- Create a dedicated test group:
  - `known_bad`
- Move clearly incorrect or awkward translations into this group
- Ensure these tests:
  - pass consistently
  - document current system limitations

---

#### 2. Audit Existing Tests for Accuracy: ✅
- Review current test suite
- Identify:
  - grammatically incorrect outputs
  - awkward but accepted translations
- For each case:
  - Move to `known_bad`, OR
  - Add comment indicating limitation

---

#### 3. Add Unit Test Coverage for Grammar Pipeline ⚠️ (NEW, HIGH PRIORITY) ✅
RESOLVED by github issue #9/PR #10

- Audit all pipeline steps:
  - fix_pronouns
  - fix_determiners
  - fix_prepositions
  - insert_copula
  - etc.
- For each step:
  - Add focused unit tests
  - Test:
    - expected transformations
    - edge cases
    - no-op behavior when not applicable
- Ensure tests are:
  - isolated (test one function at a time)
  - not dependent on full pipeline output


---

#### 4. Prioritize Backlog for Milestone 3
Focus ONLY on high-impact items:

**High Priority:**
- Morphology gaps:
  - plural handling
  - verb forms
- Grammar pipeline issues:
  - article insertion ("a here")
  - pronoun/possessive handling ("I happy group")
- Negation handling issues

**Defer:**
- Auditor edge cases
- Minor coverage/reporting issues

---

#### 5. Define Test Coverage Strategy
- Update guidelines to clarify:
  - NOT all dictionary entries require tests    ✅
- Define:
  - **Core vocabulary** → must be tested        ✅
  - **Extended vocabulary** → sampled coverage only   ✅
- Emphasize:
  - tests validate behavior, not dictionary completeness

---

#### 6. Document Known Limitations   ✅
Create or extend documentation covering:
- Grammar pipeline weaknesses
- Morphology limitations
- Gloss selection constraints

---

### ✅ Done When

- `known_bad` test group is established and populated   ✅
- Existing test suite is audited and cleaned            ✅
- Grammar pipeline has targeted unit test coverage      ✅
- High-impact backlog items are clearly identified and prioritized ✅
- Test coverage strategy is documented ✅
- Known system limitations are documented ✅

---

### 🚫 Out of Scope

- No new synonym logic
- No English → Zamgrh implementation
- No major validator/auditor enhancements
- No exhaustive dictionary test expansion

---

### 🧠 Outcome

- Stable, well-tested grammar pipeline
- Clear separation between correct and incorrect outputs
- Strong foundation for Milestone 3 (Morphology System)
