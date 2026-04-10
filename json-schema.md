# Zamgrh Dictionary JSON Schema

This document defines the structure of the Zamgrh dictionary used by
the translator.

The dictionary is a JSON array of entry objects. Each entry represents
a single Zamgrh word and its associated linguistic data.

---

## Top-Level Structure

    [
      { ...entry... },
      { ...entry... }
    ]

- The root must be a **list (array)**.
- Each item must be a valid **entry object**.

---

## Entry Object

### Required Fields

    {
      "word": "string",
      "pos": ["..."],
      "english": [{ "gloss": "string", "weight": number }]
    }

---

### `word`

- **Type:** string
- **Description:** The Zamgrh word
- **Constraints:**
  - Lowercase recommended
  - Should only use allowed Zamgrh characters: `z a m g r h n b !`

**Example:**

    "word": "bra!n"

---

### `pos` (Part of Speech)

- **Type:** array of strings
- **Allowed values:**

| Value    | Meaning        |
|----------|----------------|
| noun     | noun           |
| verb     | verb           |
| adj      | adjective      |
| adv      | adverb         |
| prep     | preposition    |
| pron     | pronoun        |
| det      | determiner     |
| aux      | auxiliary verb |
| interj   | interjection   |
| conj     | conjunction    |
| proper_noun| proper noun  |

**Example:**

    "pos": ["noun"]

- Must be a non-empty list
- Each value must be one of the allowed POS types
- Duplicate POS entries are discouraged (may warn in future)

---

### `english`
- **Type:** array of objects
- **Description:** English meanings of the word

Each object must contain:
    {
      "gloss": "string",
      "weight": number (optional)
    }

- `gloss`: English translation (required)
- `weight`: relative importance (0.0–1.0)

**Rules:**
- `weight` is optional
- `weight` is recommended when multiple glosses are present
- If only one gloss exists, `weight` may be omitted

**Example:**
    "english": [
      { "gloss": "eat" }
    ]

    "english": [
      { "gloss": "eat", "weight": 1.0 },
      { "gloss": "devour", "weight": 0.8 }
    ]
---

## Optional Fields

---

### `source`

- **Type:** string
- **Description:** Indicates the origin and reliability of the entry

**Allowed values:**

| Value              | Meaning |
|--------------------|--------|
| `canon`            | From canonical reference material (authoritative source) |
| `observed`         | Seen in actual usage (e.g., gameplay/chat), appears well-formed |
| `observed_variant` | Seen in usage but likely a misspelling, stylistic variant, or noisy form |
| `normalized`       | Cleaned or standardized form derived from observed input |
| `inferred`         | Constructed or hypothesized to fill gaps in the language |
| `group_standard`   | Explicitly chosen preferred form among alternatives |

**Notes:**
- This field is intended to support future decisions about translation quality, filtering, and normalization.
- When in doubt, prefer the most conservative accurate label (e.g., `observed_variant` over `canon`).

**Examples:**

    "source": "canon"

    "source": "observed_variant"

---

### `confidence`

- **Type:** number (0.0–1.0)
- **Description:** Confidence in correctness or interpretation

**Example:**

    "confidence": 0.9

---

### `phonetic`

Provides pronunciation guidance.

    "phonetic": {
      "approx": "string",
      "syllables": ["..."]
    }

- `approx`: English-like approximation
- `syllables`: syllable breakdown

**Example:**

    "phonetic": {
      "approx": "gonna",
      "syllables": ["gan", "na"]
    }

---

### `examples`

- **Type:** array of example objects

    "examples": [
      {
        "zamgrh": "string",
        "english": "string"
      }
    ]

**Example:**

    "examples": [
      {
        "zamgrh": "Mah ganna nam bra!n.",
        "english": "I will eat a brain."
      }
    ]

---

### `usage`

Describes tone or contextual usage.

    "usage": {
      "tone": ["..."]
    }

Common tone values:
- `neutral`
- `aggressive`
- `hungry`
- `predatory`
- `deceptive`
- `refusal`

**Example:**

    "usage": {
      "tone": ["aggressive"]
    }

---

### `synonyms`

- **Type:** array of strings
- Lists equivalent Zamgrh words

    "synonyms": ["nam"]

---

### `preferred`

- **Type:** boolean
- Indicates preferred word among synonyms

    "preferred": true

---

### `notes`

- **Type:** string
- Freeform human-readable notes

    "notes": "Used primarily in aggressive contexts."

---
### `reviews`
- **Type:** object
- **Description:** Stores validation review metadata for specific checks

Each key represents a specific review type. Example:

    "reviews": {
      "semantic_consistency": {
        "status": "approved",
        "reviewer": "string",
        "date": "YYYY-MM-DD",
        "hash": "string",
        "notes": "string (optional)"
      }
    }

**Rules:**
- Keys must correspond to known review types (validator-defined)
- Each review object:
  - `status` must be `"approved"` to suppress warnings
  - `hash` must match the computed hash of relevant fields
- If the hash does not match, the review is considered **stale**

**Notes:**
- Reviews are **scoped to specific validation concerns**
- Hashes should be computed **only from relevant fields**, not the full entry
- Unknown review types may generate warnings (validator-defined
  behavior)

---
## Full Example Entry

    {
      "word": "barg",
      "pos": ["verb"],
      "english": [
        { "gloss": "eat", "weight": 1.0 },
        { "gloss": "devour", "weight": 0.8 }
      ],
      "phonetic": {
        "approx": "barg",
        "syllables": ["barg"]
      },
      "examples": [
        {
          "zamgrh": "Ma ganna barg harmanz!",
          "english": "We will devour humans!"
        }
      ],
      "synonyms": ["nam"],
      "preferred": false,
      "usage": {
        "tone": ["aggressive"]
      },
      "source": "group_standard",
      "confidence": 0.85,
      "notes": "Stronger, more aggressive form of 'eat'."
    }

---

## Validation Rules

### Required vs Optional Fields
- Required fields must always be present and valid
- Optional fields:
  - May be omitted
  - May be empty (e.g., empty list, null, or empty string where appropriate)

### Unknown Fields
- Additional fields not defined in this schema are:
  - Allowed
  - Ignored by the validator (for forward compatibility)

### Casing
- `word` should be lowercase
- Non-lowercase entries will generate a **warning**, not an error

---

## Design Principles

- **Human-readable**: easy to edit collaboratively
- **Machine-readable**: strict structure for validation
- **Extensible**: supports future features (grammar, phonetics, tone)
- **Traceable origins**: `source` enables tracking provenance and reliability
- **Weighted meanings**: enables better reverse translation

---

## Future Extensions (Planned)

- Grammar roles / argument structure
- Conjugation or tense hints
- Frequency data
- Contextual translation rules
- Source-aware translation preferences (e.g., prefer `canon` over
  `observed_variant`)
