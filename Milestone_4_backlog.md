# Backlog items found during milestone 4

## POS-aware unknown sorting is one-way

We try to rerank candidates based on POS and context, but this is done
before the grammar pipeline has had a chance to insert information
that could be useful to that decision:
  "mah zambah maz haz graam"
fails to resolve "graam" because there is no determiner, and
insert_articles doesn't insert "a" because the word remains unknown.

Resolution not trivial, multiple options exist.   Do not attempt to
solve yet

## fix_determiners misalignment with resolver

`fix_determiners` treats words with an empty pos set as unknown, but
does not make use of information about unknowns provided by resolver.
It is inconsistent with the resolver.

## Antiquated code in fix_object_pronouns

The function is very old and works strictly as a series of
string-based hacks, ignoring information in the token and failing to
function in the presence unknown words with fuzzy match candidates.

## fix_prepositions extremely limited

Function only handles "to I" -> "to me" via hardcoded string hacks.
Would not work with arbitrary prepositions.   Makes no use of token
POS.  Unknown handling implicit, unknowns simply ignored.

## insert_copula has some dead logic

There is code in `insert_copula` that checks that `is_unknown` is
fales in a place where it is not possible for is_unknown to be true
because in that place it is also necessary for POS to be set --- and
it never is if `is_unknown` is true.   This dead logic should be
removed.

## decide whether unknowns should ever trigger copula insertion

Right now, unknowns never trigger copula insertion because they have
no implicit or explicit part of speech, and are ignored by
insert_copula.  Decide what the correct way to handle them is, and
keep the pipeline consistent in doing so.

## align morphology policy with grammar expectations

Right now, normalize_morphology will attach a "s" form to the features
of an unknown if it ends in "z", but will not attach an "ing" form if
it ends in "!ng".   Thus, unknowns ending in "!ng" are never
candidates for possible gerund or participle handling.

Revisit whether -ing should be allowed for unknowns as a syntactic
hint (not lexical commitment)

## Explicit “unknown policy” for POS-dependent steps
Define a global policy:
  -  Unknown tokens:
     -   ignored by POS-based grammar? (current)
     -   or assigned fallback POS?
     -   or handled per-step?

## Add a debug signal for skipped actions

Add debug logging to insert_copula such as:
```
if debug >= 2 and token["unknown"]:
    print("  [copula skipped: unknown token]")
```

## fix_verb_agreement implicit behavior

Unknown tokens used as subjects are treated as:
 -  singular by default
 -  plural if -s morphology is present

DECIDE: should low-confidence tokens be allowed to drive agreement?

## classify_subject legacy code

classify_subject will flag a word as third person if it ends in "s",
and either no token exists OR there is no morphology denoting it as
"s" form.   Known words that end in "z" will be given the "s" form,
and so should not trigger this fallback.

It should be the case at this point that even unknown words will have
tokens and will be given "s" form if they end in "z", and in this case
will be present as both the "raw" and "word" parts of a token --- and
cannot therefore end in "s".

So this fallback to string ending with "s" should actually be dead
code and should be removed.

## Should we flag "low confidence" subjects in the context structure?

When unknowns are selected as potential subjects, should we flag them
so that downstream can determine how much that potential subject
marking can influence agreement?

## Multi-word gloss structural ambiguity
Multi-word glosses currently store a single POS set on the token,
which may not accurately reflect the POS of individual components
(e.g., "going to" = verb + particle).
Future work: consider per-part POS or composite POS handling.
