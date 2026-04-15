# Backlog items addressed in milestone 2 sprints 6-8

## 🧠 Key Directional Insight

- “Canon” is effectively **historical reference, not absolute truth**
- The `source` field will become important for:
  - future translation weighting
  - dialect handling
  - mode-based behavior (strict vs permissive)

(This is not immediate work, but should inform future design decisions.)

## 🔴 High Priority

### 1. Synonym System Completion
- Define clear rules for:
  - true synonyms vs distinct entries
- Enforce:
  - symmetric synonym relationships
  - single `preferred: true` per synonym group (warn if violated)
- Annotate existing gloss clusters appropriately

Status:  DONE

---

### 3. Grammar Pipeline Unit Test Coverage
- Audit all pipeline steps for missing unit tests
- Add focused unit tests per function
- Verify edge cases and expected transformations
- Decouple tests from known incorrect behavior

STATUS: COMPLETED by PR #10 (issue #9)

---
## 🟡 Medium Priority (Follow-on Work)

---

### 4. Validator Enhancements (Targeted)
- Warn on:
  - asymmetric synonym relationships
  - multiple `preferred: true` in a synonym group
- (Optional) Normalize synonym lists:
  - deduplicate
  - sort

Status: Warnings implemented, not the optional suggestions

---

### 5. Test Suite Legitimization (Deferred Cleanup)
- Identify tests relying on:
  - incorrect English
  - broken morphology
- Tag or document as:
  - `KNOWN_INCORRECT_BEHAVIOR`
- Do NOT fix yet (wait for morphology improvements)

Status:  Tests reviewed and moved to "known_bad"

## 🟢 Low Priority

---

### 7. Coverage Strategy Refinement
- Define:
  - core vs extended vocabulary
- Reduce noise from unused entries

Status:  Dictionary guidelines augmented to define testing needs for
expanded vocabulary


## ❌ Completed / Obsolete (Remove from Backlog)

- Gloss deduplication strategy (replaced by synonym system)
- Dictionary normalization framework (handled via guidelines + validator)
- Multiple gloss warning logic (implemented and improved)
- Schema drift prevention (resolved via validator + guidelines)
- ma/maz plural detection issue (resolved)
- General structural validation gaps (resolved)
- "mah" definition and downstream code implications fixed

# Deferred backlog items

## 🔴 High Priority

### 2. Preferred Word Behavior in Translator
- Define how `preferred` affects:
  - English → Zamgrh translation
- Ensure deterministic output when multiple candidates exist
- Document behavior clearly

STATUS:  DEFER!   The "preferred" logic is part of English->Zamgrh
translation, which is still several milestones in the future.


---

## 🟡 Medium Priority (Follow-on Work)


### 3. Audit Signal Refinement
- Distinguish:
  - Zamgrh tokens vs English pipeline tokens
- Ignore English morphology in audit output
- Improve gloss cluster classification:
  - synonym candidates vs semantic conflicts

---

## 🟢 Low Priority / Deferred

### 6. Dialect Handling / Normalization Layer
- Map observed usage → canonical forms
- Likely part of future milestone (not current focus)

---

### 8. Metadata Utilization
- Use:
  - `source`
  - `confidence`
- For future translation prioritization

---

### 9. Output / UX Improvements
- Verbosity modes for audit script
- Collapsing long output sections
- Formatting consistency



# NEW ITEMS found during sprint 7 and 8

### Auditor Improvements
- Auditor does not detect an English gloss as "used" if it appears in plural form in tests but singular in dictionary
- Auditor does not detect gloss "at the" as used even when exercised in tests
- Auditor does not recognize singular/plural equivalence when checking gloss coverage (e.g., "barricade" vs "barricades")

### Grammar Pipeline Issues
- Article insertion produces incorrect forms (e.g., "grahm haarh
  harman" translates to "come a here human" instead
  of "come here human", and "give an me apple" instead of "give me an
  apple")
- Pronoun selection and placement issues (e.g., "I happy group"
  instead of "my happy group") (Need actual example of this, not
  currently able to reproduce!)
- General grammatical breakdown in complex sentences (word order,
  agreement, missing possessives)  (need specific examples!)

### Translation Quality / Known Limitations
- Poor handling of multi-clause sentences
- Awkward or incorrect handling of negation (e.g., "Na, gaa maz nah
  bang zambahz, bangbangman" is mistranslated "do not shoot
  zombies a headhunter"  instead of "do not shoot zombies,
  headhunter")
   - "Na, gaa maz nah bang zambahz, bangbangman" translates to
     "No you must do not shoot zombies a headhunter" instead of
     "No you must not shoot zombies a headhunter"
- "highest weight or first found" gloss selection limitations leading
  to unnatural English output
- "bang" meaning "shoot" is OK, but many zombies use "bang bang" to
  mean "shoot".  We currently translate "bang bang" as "shoot shoot".

### Grammar & Output Formatting Issues
 - Punctuation is not preserved or correctly handled in translation output
 - Capitalization is not preserved (output is always lowercased or normalized incorrectly)
 - Article insertion is incomplete:
   - Missing indefinite articles (e.g., "make report" → should be "make
    a report")
 - Example failing case:
   - Input: ("Mah zambah maz ma!g razbarh zaa za narz", "I must make
    report to the nurse")
   - Expected: "I must make a report to the nurse"

### Plural morphology gaps

 - Current scheme is too simple:
   - if zamgrh word not found in dictionary:
       - does it end in "z"?
          - if so, does the word with "z" stripped off exist?
              - if so, use "gloss" + s to represent it
 - causes auditor flag to suspect pairs of unrelated words differing
   only by final "z" as potential plural duplicate  (e.g. "an" ("an")
   and "anz" ("end"))
 - Doesn't handle some cases like "narz"/"narzaz" (nurse/nurses) where
   zamgrh plural is based on phonetic representation of English
   plural, not *spelling* of English plural. --- this is a phonetic
   plural pattern and should be addressed in milestone 4 rather
   than milestone 3
 - Mishandling of plural you
    - some zombies use "gaaz" or "gahz" as plural of
      "gaa"/"gah" ("you") and this is translated as "yous" with current
      system
    - `zamgrh_to_structure` breaks badly on plural you like this, and
      other plurals.   (This was deferred because
      `zamgrh_to_structure` is only used for debugging output at this
      time)

### other morphology issues
  - We do not currently recognize Zamgrh words ending in "!ng" as
    gerunds or present participles.  "Zah barg!ng zambah !z habbah"
    should be "The eating zombie is happy" (eating as present
    participle).  Today we get "The [barg!ng] zombie is happy."

### Other pipeline issues
  - "Barg!ng bra!nz ma!gz mah zambah
    habbah" should be "Eating brains makes me happy" (eating as
    gerund) gives us "[barg!ng] brains make I happy", exposing both a
    gerund morphology problem *and* an object pronoun error.

