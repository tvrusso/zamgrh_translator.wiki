# Backlog issues found during milestone 3

## 🧠 Directional Notes
- “Canon” should be treated as **historical reference, not absolute truth**
- The `source` field will later support:
  - translation weighting
  - dialect handling
  - mode-based behavior (strict vs permissive)
- Not immediate work, but should guide future design decisions

## English Rendering Improvements (Post-M3 or M4)
- Handle spelling adjustments for -ing forms:
  - "make" → "making"
  - "embrace" → "embracing"
  - "run" → "running" (doubling rules, if desired)

## Zamgrh !ng morphology improvements
- Handle doubling of final consonants:
  - "ran"/"rann!ng"
  - "g!b/"g!bbing"

## Possessive pronoun "your" improvements

- "gaa" means "you" and "gaarh" or "gaar" could be recognized as
  "your" ("rh" and "r" are both in common use here)
- "gaarh" was removed from the dictionary in anticipation of getting
  this fixed, so is currently flagged as an unknown word.  Neither
  "gaar" nor "gaarh" are in the "canon", but are in common use.

## Dictionary Curation: check dictionary entry for "razbarh"

- this looks questionable and doesn't really fit well with normal
  zamgrh construction ("Report" would more likely be "rabarhz" or
  even "r!hbarhz", using the "z" to approximate the "t" sound)
- Word added in very early development, prior to creation of git repo,
  perhaps AI-generated from dialog without manual review?
- Currently in as "group_standard", probably should be "observed"?


## Define and enforce normalization stage ordering across pipeline

  -  “Discovered during morphology work (Sprint 1/2)”
  -  “Affects interaction between morphology + normalization +
     auxiliary handling”

# Backlog items deferred from milestone 2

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
- Punctuation not preserved
  - Punctuation is not just formatting, it has meaning and that is
    being discarded.  "Let's eat, grandma" means something different
    if the comma is removed.   This has downstream effects on our
    grammar engine, making it difficult to correctly locate subjects
    in complex sentences.
- Negation handling is poor
  - grammar_postprocess blindly replaces "not" with "do not" without
    regard to singular/plural (e.g. never replaces with "does not"), and
    this is far too restrictive in the first place.  "Mah zambah !z nah
    habbah" should not turn into "I am do not happy"
  - Many zamgrh words have a "na" prefix to indicate negation of a
    base word, and double negatives are legal:
      - "mrh" = "alive"
      - "namrh" = "dead"
      - "nah-namrh" = "undead"
    We should recognize that.  Morphology?
- Gloss selection:
  - overly simplistic (first/highest weight)
  - ambiguous words translated rigidly.  Example: "An" can mean "and"
    (conjunction) or "a/an" (article) but we always translate as "and".
- Repetition issues:
  - “bang bang” → “shoot shoot”, should be "shoot"
  - not all doubled words collapse

---

## 📝 Formatting Issues
- Capitalization inconsistent
  - over-aggressive downcasing discards capitalization of proper nouns
- Output normalization too aggressive

# Issues identified and backlogged between milestones 3 and 4

## Token-First Pipeline
- words become derived, not primary

## Token alignment issues
- pipeline steps can add words or replace several words with one word
  (e.g. `insert_copula` can insert "am", "are", or "is",
  `fix_am_progressive` can insert "am", `simplify_subject` can replace
  "my zombie" with "I")
- This causes misalingment between word list and token list,
  complicating the location of tokens for words in subsequent steps.
- These steps must be able to insert or merge tokens as appropriate to
  maintain 1:1 token:word alignment.
  - insertion of words like "am", "are", "is" shouldn't be much of a
    challenge, one inserts an appropriate token.
  - merging of tokens could be more challenging, although the case of 
    `simplify_subject` is probably trivial --- replace the "my" and
    "zombie" token with a single "I" token and set its POS to pronoun.
  - `dedupe_function_words` simply deletes words when they're
    repeated.   The same thing has to be done to the tokens associated
    with them
  - Going to a "token-only" pipeline could make this an easier task.

# FIXED between milestones 3 and 4

### Verb Inflection Awareness
- make `inflect_verb` aware of features (not just strings)

### Pipeline unit tests do not currently support morphology-aware tokens

-  Now that we have morphology-aware tokens being passed in to the
pipeline steps, our test harness for pipeline unit tests is relying on
the fall-back behavior of those pipeline steps when no tokens are
passed in.   We should fix that someday.

### Grammar pipeline -> properly add copulas with present participles

- "Mah zambah razbarh!ng bar bra!nz" should be "I am reporting for
  brains", currently get "I reporting for brains"

### grammar pipeline -> unknown plurals agreement

- Unknown words ending in z are currently flagged by morphology as
  plurals, but the grammar pipeline doesn't use these features and
  does not make verbs agree with plural unknown word subjects

### grammar pipeline : Subject detection incorrectly prefers noun over governing gerund phrase

"Eating brains is nice" incorrectly changed to "eating brains are
nice" by `fix_verb_agreement` in test harness unit tests.
