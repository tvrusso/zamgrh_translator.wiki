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
# 📦 Backlog — Post Sprint 2 (Schema Standardization)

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

---

# 📦 Backlog — Post Sprint 3 Duplicate & Variant Cleanup Goal: Remove redundancy and normalize word forms

### 🟡 Validator Improvements
- Refine “unused dictionary entries” warnings
  - Avoid flagging all unused words as noise
  - Possibly introduce threshold or category (e.g., core vs extended vocab)

- Add optional warning for unknown fields in dictionary entries
  - Currently ignored by design
  - May help catch typos later

- Improve synonym awareness in validator
  - Reduce duplicate-gloss warnings when synonyms are explicitly annotated
  - (Partially implemented, but could be extended)

---

### 🟡 Audit Script Enhancements
- Split gloss cluster output into:
  - Missing synonym annotations
  - Possible semantic conflicts (same gloss but different meaning/usage)

- Improve plural detection heuristics
  - Avoid false positives like `ma ↔ maz`
  - Possibly incorporate POS or known morphology rules

---

### 🟡 Dictionary / Language Curation
- Review remaining gloss clusters:
  - `hab` / `haz`
  - `gan` / `ganna`
  - `gaa` / `gah`
  - `ahz` / `ma`
- Decide:
  - true synonyms → annotate
  - distinct meanings → differentiate glosses

- Audit entries marked as `canon` that may actually be:
  - `observed_variant`
  - incorrect (e.g., `ma` vs `maz` confusion)

---

### 🟡 Structural Design (Future)
- Consider splitting plurality into:
  - `subject_plural`
  - `object_plural`
  (instead of single global `plural` flag)

- Decide long-term contract of `zamgrh_to_structure`:
  - fully surface-realized (current direction) vs abstract representation

---

### 🟢 Nice-to-Have / Future
- Frequency or usage weighting for gloss selection
- Source-aware translation preferences (`canon` > `observed_variant`)
- Expand morphology beyond plural (tense, aspect, etc.)

### 🔴 Morphology Bug: Incorrect Pronoun Pluralization
- Issue: normalize_morphology produces invalid English forms (e.g., "yous")
- Root cause: pluralization applied uniformly without POS awareness
- Fix:
  - Make pluralization POS-aware (skip pronouns)
  - Define rules for irregular forms (you, we, they, etc.)
- Affects:
  - Translation output
  - Regression tests (currently encode incorrect behavior)

--- 
### 🔍 Audit Refinement — Gloss Cluster Classification

This is an elaboration of an item already noted above
- Split gloss cluster audit output into two categories:
  - Missing synonym annotations:
    - Words share gloss and POS
    - Likely true synonyms
    - Action: add `synonyms` field
  - Possible semantic conflicts:
    - Words share gloss but differ in POS or usage
    - May represent distinct meanings or ambiguity
    - Action: review manually (do NOT auto-merge)

- Goal:
  - Reduce ambiguity in audit output
  - Provide clearer guidance for dictionary cleanup decisions

- Notes:
  - Builds on existing gloss cluster + synonym filtering
  - Should not introduce strict validation (still informational)

--- 
Found during sprint 4:

### 🟡 Dialect Handling: Non-canonical Usage Normalization
- Issue: Common observed usage uses canonical words incorrectly (e.g., "hab" used as "have")
- Goal: Support permissive interpretation without polluting canonical dictionary
- Approach:
  - Add optional normalization layer before lookup
  - Map common observed forms → canonical equivalents
  - Possibly gated by mode (strict vs permissive)
- Examples:
  - hab → haz (when used as auxiliary)
- Notes:
  - Do NOT reintroduce ambiguity into dictionary entries
  - Keep canonical meanings authoritative

### 🟡 Testing: Grammar Pipeline Unit Test Coverage
- Issue: Some pipeline steps (e.g., `resolve_hab_ambiguity`) lack direct unit test coverage
- Goal: Ensure all grammar pipeline functions are explicitly tested and validated in isolation
- Tasks:
  - Audit all pipeline steps for missing unit tests
  - Add focused unit tests per function (not just integration coverage)
  - Verify edge cases and expected transformations per step
- Notes:
  - Current behavior may be implicitly tested via integration tests
  - Explicit unit tests improve debuggability and prevent regressions
    during refactors

### 🟡 Ambiguity: Phonetic Collision Handling
- Issue: Words like "gan" map to multiple unrelated meanings ("will", "can", "gun")
- Goal: Separate phonetic overlap from lexical meaning
- Approach:
  - Keep dictionary entries semantically clean
  - Handle ambiguity via normalization or context-aware pipeline steps
- Examples:
  - gan → ganna (aux context)
  - gan → gun (noun context)

### 🟡 Audit: Reduce False Positives in Plural Detection
- Issue: Heuristic flags unrelated pairs like "ma" ↔ "maz"
- Goal: Improve signal quality of plural detection
- Ideas:
  - Require POS match (noun ↔ noun)
  - Require shared gloss or semantic similarity
  - Exclude known non-morphological pairs
---
## Found in  sprint 5

### 🟡 Audit: Distinguish English Morphology vs Dictionary Gaps
- Current audit flags "eating", "scars", etc.
- These belong to future morphology system (Milestone 3)
- Improve audit to:
  - ignore inflected English forms
  - focus only on base lexical gaps

---
## found in sprint 6

### Audit: Make auditor aware of dual-domain pipeline (Zamgrh + English)

   - Distinguish Zamgrh input vs English pipeline input contexts
   - Avoid flagging valid English tokens in pipeline tests as Zamgrh unknowns
   - Optionally segment audit by test type:
       - Zamgrh → English tests
       - English pipeline unit tests
   - Consider separate validation paths for each domain

### insert_copula:  current pipeline test seems to strip brackets

Pipeline test
   ("[flargh] bad", "flargh bad")

   for insert_copula shows that insert_copula is stripping the brackets
   from around flargh.  It should not, and this test is capturing
   incorrect behavior.

   However if you enter "flargh bah" into the translator, flargh gets
   brackets and insert_copula does NOT do this.   So there is
   something that the test harness is doing to the output that may not
   be the same as what the translator does.

### Tests relying on incorrect English and morphology rules

Guidelines developed in sprint 6 say:
```
## 10. Testing Expectations

- Every meaningful entry SHOULD be exercised by tests eventually
- Tests should NOT rely on:
  - incorrect English
  - missing morphology
  - accidental ambiguity
```

BUT:

Many of these tests capture incorrect behavior precisely because we
were trying to produce regression tests of what we do now, not codify
*correct* behavior from morphology that is currently incorrect.  But
all of these will need to be fixed later.

 TEST_GROUPS:
 - Morphology
   - ("gahz", "Yous"),  # should not add "s"
 - Morphology interactions:
   - ("gahz gan barg bra!nz", "Yous will eat brains"),  # see above
 - stress tests:
   - ("nah maz barg bra!nz", "Do not must eat brains"),  # should be
                                                         # "must not eat brains"
 - stress pipeline interactions:
   - ("mah zambah maz gan barg bra!nz", "I must will eat brains"),
   - ("mah zambah gan maz barg bra!nz", "I will must eat brains"),
   - ("nah maz barg bra!nz", "Do not must eat brains"),
   - ("maz nah barg bra!nz", "Must do not eat brains"),
   - ("nah nah maz barg bra!nz", "Do not do not must eat brains"),

 - decision tests:
   - ("mah zambah maz gan barg bra!nz", "I must will eat brains"),
   - ("nah maz barg bra!nz", "Do not must eat brains"),
   - ("maz nah barg bra!nz", "Must do not eat brains"),

 - Weird but valid:
   - ("gahz gahz g!b bra!nz", "Yous yous give brains"),

 - torture tests:
   - ( "nah mah zambah maz gan barg bra!nz an flargh zaa gaa",
       "Do not I must will eat brains and [flargh] to you"),
 - edge case hardining multiple clauses:
   - ( "zambah barg bra!nz an harman ran nahaarh",
       "Zombie eats brains and a human go away"),
   - ( "mah zambah maz barg bra!nz an zmazh harman an ran nahaarh",
       "I must eat brains and smash a human and goes away"),
   - ( "zambah barg bra!nz arh harman barg zarram",
       "Zombie eats brains or a human eat a serum"),

There are probably more, but these stand out

### questionable dictionary entries:
Both of these are actually incorrect according to canon and not even
in common use:
   - "mah" has glosses "I", "me", and "my".  But "mah" is not used as
     "I" in zamgrh, we use "mah zambah" ("my zombie") for all
     self-references (I, me, myself) and canon is that mah is strictly
     the possessive pronoun "my".
   - "ma" has glosses "we" and "us" but this is not canon, and canon
     uses instead things like "mah gang" for "us" and "we", or "mah
     zambah brazzahz" or "mah zambah brazzahz an zazzahz" ("My zombie
     brothers and sisters", with variant spellings common).

The incorrect glosses for "mah" should be removed and "ma" should be
removed altogether.  It would be better to translate the
circumlocutions word for word than to try to force them into the
personal pronouns at this time (though that would be a possible change
later).

### "canon" really just means one or two articles on a wiki

The wiki was written by a player who called himself Nome Chompsgi, who
attempted to write down what he'd heard in game, representing himself
as "The linguistics department of Oxford."   The dictionary there is
small and contains only some basic words in one preferred spelling.

A "canonical" lecture by the zombie scholar "Wolfgang Puck" at the
Quartly Study Group prior to 2007 doesn't even conform to this
dictionary exactly.

So really, "canon" is just "old literature" and everything else will
be observed, observed variant, dialect, misspellings, or group
standards.

When curating the dictionary, we have to keep that in mind and mark
sources well.
