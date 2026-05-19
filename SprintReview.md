# Sprint 1+2 review

## Outcomes

- Unknown word representation formalized
  - token has "unknown": True
  - token contains "candidates" field (may be None)
  - code that previously detected unknowns with "len(pos)==0" replaced
    with check of "unknown"
- Rendering of unknown words in final output configurable
   - "bracket" mode default  "[unknown]"
   - "raw" mode can be requested "unknown"
- all code that checks for missing tokens removed, token existence is
  enforced.   All pipeline steps rely on aligned word/token lists and
  use them.
- Multi-word glosses are not split into separate words and tokens ---
  one zamgrh word results in one token, even if the gloss is multiple
  words.
- Resolution of unknown words attempted with fuzzy matching:
  - RapidFuzz used with normalized Indel similarity scorer
  - candidates sorted by score and by Levenshtein distance
    (tiebreaker)
  - candidates reranked based on shallow part of speech analysis:
     - bias verb candidates if unknown is preceded by a noun
     - bias noun candidates if unknown is preceded by a determiner or
       verb
  - high confidence matches are used to replace the unknown
     - highest scoring match in the sorted list is used
  - tokens with only medium confidence matches are simply annotated
    with the candidate list and left unknown
- unknown handling tested at multiple levels
  - unit tests for generation of gloss token lists
  - unit testing of resolve_unknowns

## Architectural shifts

- All code that used `get_pos(word,lookup,eng_lookup)` as fallback
  when tokens did not exist has been removed.  Tokens *must* exist,
  and all POS information needed is obtained from them.   `get_pos`
  function removed.
- An unknown resolution phase was introduced immediately after
  creation of gloss tokens and before entry to grammar pipeline.
- Parameters use for unknown resolution are configurable through a
  ResolutionPolicy object passed to the resolver.
- Tokens now populated with a "word_parts" list
  - multi-word glosses are stored as-is in the "word" field
  - word_parts contains a list of every word in the gloss (even for
    single-word glosses)
  - no pipeline step uses word_parts yet nor does any pipeline step
    split the words as it works --- tokens and word lists remain aligned

## Behavioral improvements

- unknown words with multiple possible matches can be resolved using
  context-based POS bias
- Unit testing of resolver includes tests to verify that tunable
  parameters have a predictable effect on resolution

## Limitations
 - unknown handling is accidentally consistent between resolution and
   grammar stages, but not intentionally and deliberately.
   Inconsistencies can creep in.
 - There are still many pipeline steps that work purely on string
   features, some with very shallow hacks.
 - POS of multi-gloss tokens is a single set based on the POS recorded for the
   Zamgrh word, and may be inconsistent with the POS of the English
   words in the gloss.
 - normalize_morphology will recognize unknown words ending in "z" as
   potentially corresponding to some English word ending in "-s"
   ("form":["s"]) but does not recognize words ending in "!ng" as
   "form":["ing"] unless the base word is a known verb.

## Open Questions
- Should unknown tokens participate in grammar decisions?
- If so, at what confidence levels?
- Should unknown tokens be assigned fallback POS?
- Should grammar treat annotated tokens differently from unresolved
  ones?

# Milestone plan for milestone 4
Goal: Graceful degradation (major capability unlock)

- Implement fuzzy matching (edit distance / variants)
- Implement phonetic matching:
  - leverage dictionary phonetic fields
  - integrate external pronunciation reference
- Define fallback strategy:
  - pass-through vs marked unknown

