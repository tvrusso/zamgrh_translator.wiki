# Chris Task Pack (Sprint 3–Aligned)

## 1. Translation Audit → Unknown Behavior Focus
### Goal
Surface how unknowns currently behave across the pipeline (before policy is formalized)

### Task
Run inputs through the translator that include:
  - fully unknown words
  - near-miss words (triggering fuzzy matching)
  - mixed known/unknown sentences

For each output, record:
  - input
  - output
  - what feels “off”
  - categorize the issue:
    - subject detection
    - agreement
    - article insertion
    - copula behavior
    - ignored word behavior

### Constraints
  - do NOT fix anything
  - do NOT speculate about code
  - group patterns only

---

## 2. Dictionary Quality Pass (Runtime Behavior Audit)
### Goal
Find cases where dictionary + morphology + resolver interaction produces surprising or incorrect results

This is NOT about reading the dictionary directly — it is about observing runtime behavior.

### Task
For each test word or phrase:

  1. Run through the translator with:
       --debug=3

  2. Inspect token fields:
       - base
       - pos
       - features
       - unknown
       - candidates

---

### Look for These Patterns

#### A. Morphology Works (Baseline)
Example:
  harmanz

Expected:
  - base: harman
  - features: {"form": ["s"]}
  - known token

Use this to understand what “correct” looks like.

---

#### B. Morphology Gaps (High Value)
Example:
  baarg!ng

Observed:
  - base: baarg!ng
  - features: {}
  - unknown: True
  - no candidates

Problem:
  - !ng not recognized
  - base form (baarg) never considered
  - fuzzy matching never triggered

---

#### C. Near-Miss Unknowns That Fail Resolution
Look for:
  - reasonable base word exists
  - but no candidates found

Pattern:
  slightly misspelled word + suffix

Focus on:
  - cases where morphology should have exposed a base but didn’t

---

#### D. Words That Behave Unexpectedly
Look for:
  - known words producing surprising features
  - POS leading to unexpected grammar behavior

---

### Output Format
```
input: baarg!ng
observed:
  base: baarg!ng
  features: {}
  unknown: True
  candidates: []
expected:
  base: baarg
  features: ["ing"] (or equivalent)
issue:
  morphology does not recognize !ng for unknown words
impact:
  prevents fuzzy matching and downstream resolution
confidence: high
```

---

### Key Instruction
Assume the system is consistent — find where that consistency produces unintuitive results.

---

## 3. Edge Case Generator (Unknown-Focused)
### Goal
Generate sentences that stress unknown handling

### Task
Create inputs like:

A. Unknown subject cases
```
  unknown verb adj
```

B. Mixed confidence
```
  known unknown known
  unknown known unknown
```

C. Ambiguity traps
```
  harman bangbangmanz !z bah
```

D. Morphology edge cases
```
  graamz
  graam!ng
```

For each:
  - expected meaning
  - actual output
  - mismatch

---

## 4. Confidence Sensitivity Probing
### Goal
Understand how different confidence levels should behave

### Task
Use inputs like:
```
  zamba
  graam
```

For each:
  - decide expected behavior:
      replace / annotate / remain unknown
  - compare to actual result

### Output
```
input: graam
expected: annotate (medium confidence)
actual: replaced
issue: threshold too aggressive
```

---

## 5. Test Case Harvesting (Lightweight)
### Goal
Turn findings into structured test cases

### Task
For interesting cases, record:
```
  input: ...
  expected: ...
  category: subject ambiguity / unknown handling / morphology / etc
```

No code required

---

## Constraints (Important)
Do NOT:
  - modify code
  - suggest fixes
  - reason about pipeline internals

Focus only on:
  - observation
  - pattern recognition
  - structured reporting

---

## Outcome
This work will:
  - inform Unknown Policy decisions
  - expose morphology gaps
  - improve resolver behavior
  - generate high-quality test coverage
