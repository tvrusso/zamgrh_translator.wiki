# Zamgrh Dictionary JSON Schema

This document defines the structure of the Zamgrh dictionary used by the translator.

The dictionary is a JSON array of entry objects. Each entry represents a single Zamgrh word and its associated linguistic data.

---

## Top-Level Structure

```json
[
  { ...entry... },
  { ...entry... }
]
```

- The root must be a **list (array)**.
- Each item must be a valid **entry object**.

---

## Entry Object

### Required Fields

```json
{
  "word": "string",
  "pos": ["..."],
  "english": [{ "gloss": "string", "weight": number }]
}
```

---

### `word`

- **Type:** string  
- **Description:** The Zamgrh word  
- **Constraints:**
  - Lowercase recommended
  - Should only use allowed Zamgrh characters: `z a m g r h n b !`

**Example:**
```json
"word": "bra!n"
```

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
| interj   | interjection   |
| aux      | auxiliary verb |
| pron     | pronoun        |
| conj     | conjunction    |
| prep     | preposition    |
| det      | determiner     |

**Example:**
```json
"pos": ["noun"]
```

---

### `english`

- **Type:** array of objects  
- **Description:** English meanings of the word  

Each object must contain:

```json
{
  "gloss": "string",
  "weight": number
}
```

- `gloss`: English translation
- `weight`: relative importance (0.0–1.0)

**Example:**
```json
"english": [
  { "gloss": "eat", "weight": 1.0 },
  { "gloss": "devour", "weight": 0.8 }
]
```

---

## Optional Fields

---

### `phonetic`

Provides pronunciation guidance.

```json
"phonetic": {
  "approx": "string",
  "syllables": ["..."]
}
```

- `approx`: English-like approximation
- `syllables`: syllable breakdown

**Example:**
```json
"phonetic": {
  "approx": "gonna",
  "syllables": ["gan", "na"]
}
```

---

### `examples`

- **Type:** array of example objects

```json
"examples": [
  {
    "zamgrh": "string",
    "english": "string"
  }
]
```

**Example:**
```json
"examples": [
  {
    "zamgrh": "Mah ganna nam bra!n.",
    "english": "I will eat a brain."
  }
]
```

---

### `usage`

Describes tone or contextual usage.

```json
"usage": {
  "tone": ["..."]
}
```

Common tone values:
- `neutral`
- `aggressive`
- `hungry`
- `predatory`
- `deceptive`
- `refusal`

**Example:**
```json
"usage": {
  "tone": ["aggressive"]
}
```

---

### `synonyms`

- **Type:** array of strings  
- Lists equivalent Zamgrh words

```json
"synonyms": ["nam"]
```

---

### `preferred`

- **Type:** boolean  
- Indicates preferred word among synonyms

```json
"preferred": true
```

---

### `source`

- **Type:** string  
- Indicates origin of the entry

Suggested values:
- `canon`
- `group_standard`
- `inferred`

---

### `confidence`

- **Type:** number (0.0–1.0)  
- Confidence in correctness

```json
"confidence": 0.9
```

---

### `notes`

- **Type:** string  
- Freeform human-readable notes

```json
"notes": "Used primarily in aggressive contexts."
```

---

## Full Example Entry

```json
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
```

---

## Design Principles

- **Human-readable**: easy to edit collaboratively
- **Machine-readable**: strict structure for validation
- **Extensible**: supports future features (grammar, phonetics, tone)
- **Weighted meanings**: enables better reverse translation

---

## Future Extensions (Planned)

- Grammar roles / argument structure
- Conjugation or tense hints
- Frequency data
- Contextual translation rules