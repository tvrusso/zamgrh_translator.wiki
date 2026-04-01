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
