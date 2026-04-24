# Prompt:
I would like to ask some questions about available online, downloadable, machine readable dictionaries.

On a project, we are considering using the CMU Pronouncing Dictionary to get at phonetic representations of English words, and it looks like a good source.

We *also* want to have available grammatical information such as part of speech, which the CMU dictionary doesn't have.

Are there any other sources similar to the CMU pronouncing dictionary that provide part-of-speech information rather than phonetics?   We don't need definitions, just part of speech.

## response

Yes—there *are* several machine-readable lexical resources that play a
role analogous to the CMU Pronouncing Dictionary, but for
**part-of-speech (POS)** rather than phonetics. The landscape is a bit
messier, though, because POS is often treated as *context-dependent*
rather than a fixed property of a word.

Here are the main categories and concrete resources you can actually use.

---

# 1) WordNet (closest “drop-in” lexical database with POS)

The single most commonly used resource in your situation is:

* [WordNet](https://wordnet.princeton.edu/)

  * Machine-readable (various formats: plain text, Prolog, XML via wrappers)
  * Each entry is explicitly labeled with **part of speech (noun/verb/adj/adv)**
  * Widely used in NLP pipelines
  * Includes synsets and definitions (which you can ignore)

**Why it fits your use case:**

* It’s essentially a **word → POS mapping**, though organized by senses
* Easy to flatten into a dictionary like:

  ```
  word → {possible POS tags}
  ```
* Freely downloadable and stable

**Caveat:**

Multiple POS per word are common (e.g., *run* → noun + verb), and
sense structure can complicate extraction.

---

# 2) Wiktionary / Wikidata Lexemes (very rich, but noisy)

Two related options:

* Wiktionary (via dumps)
* Wikidata Lexemes

**Pros:**

* Huge coverage (far beyond WordNet)
* Explicit POS fields
* Fully downloadable dumps (XML/JSON)

**Cons:**

* Requires parsing (templates, inconsistent formatting)
* Less clean than CMUdict or WordNet

**When to use:**

* If you need **broad vocabulary coverage**, including rare or modern words

---

# 3) SPECIALIST Lexicon (UMLS)

* SPECIALIST Lexicon

**Features:**

* Large English lexicon with:

  * POS
  * Morphology
  * Variants
* Designed for NLP and biomedical text

**Notes:**

* Freely available but requires a license agreement (not restrictive, just formal)
* More structured than Wiktionary

---

# 4) CELEX / derived lexicons (if you can access them)

* CELEX lexical database

**Features:**

* POS + morphology + frequency
* Very clean structure

**Downside:**

* Not fully free (license required)

---

# 5) Treebanks (indirect but very practical)

Instead of a dictionary, you can derive one from annotated corpora:

* Penn Treebank

These provide:

* Tokens annotated with POS tags (e.g., NN, VB, JJ)

**Typical workflow:**

* Extract vocabulary
* Build:

  ```
  word → observed POS tags
  ```

**Reality check:**
Many production systems do exactly this instead of relying on a static dictionary. ([Stack Overflow][1])

---

# 6) Ready-made POS lexicons (less standardized but useful)

Examples include:

* LanguageTool dictionaries (XML POS lexicons) ([dev.languagetool.org][2])
* Apertium language data (finite-state lexicons with POS) ([Wikipedia][3])
* Research lexicons like ProPOSEL (POS + phonology combined) ([CiteSeerX][4])

These are:

* Machine-readable
* Often cleaner than Wiktionary
* But less comprehensive or standardized

---

# Important conceptual warning

What you’re asking for—*a word → single POS mapping*—is fundamentally limited:

* Many English words are **multi-POS**:

  * *fish* → noun or verb
  * *light* → noun, verb, adjective
* POS is often **context-dependent**, which is why most NLP systems use **taggers**, not static dictionaries

That’s why tools like POS taggers exist—they assign POS *in context* rather than relying purely on a lookup table.

---

# Practical recommendation (based on your use case)

If you want something closest to CMUdict in spirit:

### Best simple solution

* Use **WordNet**
* Flatten to:

  ```
  word → set of POS tags
  ```

### If you need more coverage

* Supplement with:

  * Wiktionary dump
  * or Wikidata Lexemes

### If you want higher linguistic quality

* Add:

  * SPECIALIST Lexicon
  * or CELEX (if licensing is acceptable)


[1]: https://stackoverflow.com/questions/28657434/english-dictionary-in-readable-format-text-or-xml?utm_source=chatgpt.com "nlp - English dictionary in readable format (text or xml) - Stack Overflow"
[2]: https://dev.languagetool.org/developing-a-tagger-dictionary.html?utm_source=chatgpt.com "Developing a Tagger Dictionary | dev.languagetool.org"
[3]: https://en.wikipedia.org/wiki/Apertium?utm_source=chatgpt.com "Apertium"
[4]: https://citeseerx.ist.psu.edu/document?doi=ceef5307842e0efad4f357b707663097a707b5c0&repid=rep1&type=pdf&utm_source=chatgpt.com "ProPOSEL: A Prosody and POS English Lexicon for Language Engineering"

...

# prompt

We are not worried about multiple part-of-speech issues, we are
expecting to have to deal with that.  And this project *is* an NLP (or
at least NLP-adjacent) project.

Offline use *will* be one of the desired constraints.

I don't need more than this right now, the project isn't at the stage
where we need it yet.  I am just gathering information.

This has been helpful.

## response

That makes sense—and you’re approaching it the right way by scouting
data sources early. The fact that you’re already comfortable with
ambiguity and multi-POS entries puts you ahead of a lot of typical
pitfalls.

Given your constraints (offline, machine-readable, NLP-oriented), the
combination you’re circling around is pretty much the standard
toolkit:

* **WordNet** as a clean, structured baseline POS lexicon Augment
* later with **Wiktionary** or **Wikidata Lexemes** if you need
* coverage beyond WordNet Optionally layer in something like the
* **SPECIALIST Lexicon** if morphology starts to matter

One thing worth keeping in the back of your mind as the project
evolves: even if you *start* with a static lexicon (CMUdict + POS
source), many systems eventually end up blending that with
**corpus-derived statistics** or a lightweight tagger—not because the
lexicon is insufficient, but because it helps resolve edge cases and
unknown words more gracefully.

But for a first-pass architecture, what you’re doing—pairing a
pronunciation dictionary with a POS lexicon—is a very solid and common
design.

When you get closer to implementation, the interesting challenges
usually aren’t *finding* the data, but things like:

* normalizing tokenization across sources (CMUdict vs WordNet vs Wiktionary)
* handling inflected forms vs lemmas
* deciding how aggressively to pre-expand variants vs compute them on the fly

If you want to revisit it later, I can help you think through those
integration details or sketch a pipeline that keeps everything offline
and fast.
