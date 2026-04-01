# 🚧 Phase 1: Behavior Correction Roadmap

## Step 1 — Lock in current vs desired behavior

Before changing code:

1. Duplicate a small subset of tests
   - Keep current ones (behavior lock)
   - Add new ones with *correct English expectations*

Example:

```python
# current behavior (lock)
("He give brains", "He give brains")

# desired behavior (new)
("He give brains", "He gives brains")
```

👉 These new tests should FAIL initially.

---

## Step 2 — Move responsibility into `inflect_verb`

Current:
- `inflect_verb` = mechanical
- `handle_main_verb` = decision maker

Target:
- `detect_subject` → facts
- `detect_auxiliary` → facts
- `inflect_verb` → decision + transformation

Modify `inflect_verb`:

```python
def inflect_verb(context):
    word = context["word"]

    if not context.get("has_subject"):
        return word, False

    if context.get("has_aux"):
        return word, False

    is_third_person = context["is_third_person"]
```

👉 First intentional behavior change.

---

## Step 3 — Fix subject detection weaknesses

### Problem cases:
- "The zombie eat brains"
- "The big zombie eat brains"
- "Zombie eat brains"

### Fix direction:
Improve `detect_subject` to:
- Look beyond just `prev`
- Handle determiners and adjectives
- Handle multi-word noun phrases

### Minimal approach:
Walk backward until:
- noun → subject found
- verb/aux → stop

---

## Step 4 — Fix auxiliary detection properly

Current approach is fragile.

Improve:
- Treat auxiliaries as a chain
- Look back consistently (1–2 tokens)

Goal:
- "He will eat" → no inflection
- "He must eats" → corrected to "must eat"

---

## Step 5 — Clean verb normalization

Add normalization inside `inflect_verb`:

1. Normalize verb to base form
2. Reapply correct inflection

Prevents:
- "eats" → "eatses"
- inconsistent stripping

---

## Step 6 — Turn on “correct” tests gradually

Do not flip everything at once.

### Suggested order:
1. Pronouns (he/she/it)
2. Simple nouns
3. Multi-word subjects
4. Auxiliary interactions

---

## Step 7 — Simplify `handle_main_verb`

Final shape:

```python
def handle_main_verb(context):
    context = detect_subject(context)
    context = detect_auxiliary(context)
    return inflect_verb(context)
```

---

## 🧠 Key Design Goal

By end of Phase 1:

- Logic lives in:
  - `detect_subject`
  - `detect_auxiliary`
  - `inflect_verb`

- `fix_verb_agreement` becomes a dispatcher

---

## ⚠️ Common Pitfalls

- Mixing refactor + behavior ❌
- Fixing too many cases at once ❌
- Skipping normalization ❌

---

## ✅ Success Criteria

These all pass:

```
He give → He gives
She eat → She eats
They eats → They eat
The zombie eat → The zombie eats
The big zombie eat → The big zombie eats
He will eats → He will eat
```

# Step 3 guidance:
Perfect — this is exactly the right moment to introduce a real subject detection model without over-engineering it.

Let’s design something clean, incremental, and test-driven.

---

# 🧠 Goal

Replace:
“look at prev”

with:
“scan backward intelligently to find the true subject head”

---

# 🧩 Core idea: backward scan with rules

You want a function like:

def detect_subject(context) -> (has_subject, is_third_person):

Internally:

subject = find_subject_head(context)

---

# 🔍 Step 1 — Backward scan skeleton

Start simple and structured:

def find_subject_head(context):
    tokens = context["result_so_far"]  # you'll need to pass this in
    i = len(tokens) - 1

    while i >= 0:
        word = tokens[i]
        pos = get_pos(word, ...)

        # --- STOP CONDITIONS ---
        if "verb" in pos or "aux" in pos:
            return None

        # --- SUBJECT CANDIDATE ---
        if "noun" in pos or word in PRONOUNS:
            return word

        # --- SKIP WORDS ---
        i -= 1

    return None

---

# 🧠 Step 2 — Define categories

You need explicit buckets (this is where clarity comes from):

PRONOUNS = {"I", "you", "he", "she", "it", "we", "they"}

SKIP_POS = {
    "adj",     # big, scary
    "adv",     # quickly, often
    "det",     # the, a
    "prep",    # with, of
    # (you may not have all these tagged yet — that's OK)
}

---

# 🧱 Step 3 — Refine scan behavior

Rule 1: Skip irrelevant words

if pos & SKIP_POS:
    i -= 1
    continue

---

Rule 2: Stop at clause boundary

if "verb" in pos or "aux" in pos:
    break

This prevents:
The zombie eating brains eat more
                ^ stop here

---

Rule 3: First valid noun/pronoun wins

if "noun" in pos or word in PRONOUNS:
    return word

---

# ⚠️ Step 4 — Known limitation (we accept for now)

This WILL fail:

The group of zombies eat brains
                ^ picked incorrectly

It will grab "zombies", not "group".

That’s OK for now — don’t solve it yet.

---

# 🧠 Step 5 — Determine plurality

Once you have subject_word:

def classify_subject(word):
    if word in {"he", "she", "it"}:
        return True  # third person singular
    if word in {"I", "you", "we", "they"}:
        return False
    if word.endswith("s"):
        return False  # plural
    return True  # singular noun

---

# 🧩 Step 6 — Final detect_subject

def detect_subject(context):
    subject = find_subject_head(context)

    if not subject:
        return False, False

    is_third_person = classify_subject(subject)
    return True, is_third_person

---

# 🧪 What this will FIX immediately

These should now pass:

Adverbs:
The zombie quickly eat brains → eats

Prepositional phrases (partially):
The zombie with scars eat brains → eats

Pronoun separation:
He alone eat brains → eats

---

# ❌ What will STILL fail (by design)

“of” phrases:
The group of zombies eat → still wrong

Coordination:
Zombie and human eats → still wrong

---

# 🚀 Why this design is good

- Minimal change to architecture
- Test-driven progression
- Easy to extend later
- No parser explosion

---

# 🔧 Small implementation note

You’ll need to pass this into context:

"context": {
    ...
    "result_so_far": result
}

That’s the only structural change required.

---

# 🎯 Next step after this

Once this works, your next upgrade will be:

“of”-phrase handling (true head noun detection)

But don’t touch that yet — get this layer stable first.

---

If you want, next I can help you extend this to correctly handle “group of zombies” without turning this into a full parser.
