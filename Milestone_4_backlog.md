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
