# Backlog issues found during milestone 3

## Grammar Pipeline -> Subject Normalization / Agreement
- "-ing" phrases incorrectly treated as plural subjects
  - "Eating brains are nice" → should be "is nice"

## grammar pipeline -> unknown plurals agreement

- Unknown words ending in z are currently flagged by morphology as
  plurals, but the grammar pipeline doesn't use these features and
  does not make verbs agree with plural unknown word subjects

## Grammar pipeline -> properly add copulas with present participles

- "Mah zambah razbarh!ng bar bra!nz" should be "I am reporting for
  brains", currently get "I reporting for brains"

### Backlog: Feature Composition in Gloss Rendering

- Current issue:
  - Combined morphology features are not rendered correctly
  - Example:
    - barg!ngz → ("barg", {"form":"ing","number":"plural"})
    - Expected gloss: "eatings"
    - Actual gloss: "eats"

- Root cause:
  - render_gloss_with_features does not compose multiple features

- Desired behavior:
  - Features should apply cumulatively
  - Order should be deterministic (e.g., base → form → number)

- Out of scope for current milestone (morphology)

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

- "gaa" means "you" and "gaarh" or "gaar" should be recognized as
  "your" ("rh" and "r" are both in common use here)
- "gaarh" was removed from the dictionary in anticipation of getting
  this fixed, so is currently flagged as an unknown word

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

