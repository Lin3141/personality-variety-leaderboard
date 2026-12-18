# Personality Variety Leaderboard

A static preview of a leaderboard of the **Big Five personality** expressed in the texts a
language model writes: how much of each trait the texts show (**score**), and how much it
varies from text to text compared with human writing of the same kind (**variety**).

**Live page:** https://lin3141.github.io/personality-variety-leaderboard/

This repository holds only the built page. The pipeline that produces the data lives in a
separate private repository.

## What the numbers mean

For one model, one text type and one word floor:

```
Score (trait)    = mean of the model's scores on that trait, minus the human centre
Human centre     = mean over the six text types of the human mean (equal weight per type)

SD ratio (trait) = SD of the model's scores on that trait
                   ---------------------------------------
                   SD of human RAID texts of the same type

Variety          = mean of the five SD ratios
Overall          = mean of the six text types' Variety  (equal weight per type)
```

Scores are centred so human writing averages 0 across all text types: the assessment's own
zero point comes from its training data and carries no meaning here. Centring is a constant
shift, so it changes no SD, SD ratio or ranking. Human variety is 100% by definition.

Every column can be ranked; rank 1 is the highest value in the sorted column. Neither
direction is "better" -- a high neuroticism score is not a win. The page opens ranked by
openness score; there is no overall score, because five different traits do not average.

Scores come from a DLATK language-based assessment of the Big Five (openness,
conscientiousness, extraversion, agreeableness, neuroticism).

## Data snapshot

- 16 models run via OpenRouter, 6 text types, one word floor (500+), default decoding settings only
- ~100 generated texts per model x type (fewest: 65, Claude Haiku 5.5 on Wikipedia); 114 of 9,792 generated texts are not counted
  (refusals, abstentions, truncated or filtered responses)
- Human baseline: 9,654 scored RAID human documents (841-1,781 per text type), English, 100+ words

## Known limitations — read before drawing conclusions

This is a working preview, not a result. Four issues are known and unresolved:

1. **Length.** The word floor applies only to the model side; the human denominator is
   always at the human documents' natural length. Models write 520-1,090 words on average per
   cell, while RAID's Reddit, abstracts and Wikipedia documents top out at 374, 312 and 346
   words, so there is no human text of comparable length in those cells. Scoring noise falls
   with document length.
2. **What the human baseline is.** RAID has no author field. Only Reddit posts and IMDb
   reviews are individually authored; Wikipedia articles, BBC news, arXiv abstracts and the
   `books` plot summaries are collaborative or institutional, so in those four types the
   denominator is genre variance, not between-person variance.
3. **Who the humans are.** There are no demographics for the human writers, and the number
   of distinct writers behind the 9,654 documents is unknown. Expect selection biases
   (for example, who posts on Reddit or writes film reviews).
4. **Precision.** Each cell has ~100 texts. Read the ranks as rough tiers.

"Default settings" also differ by provider, and decoding temperature affects output
diversity directly.

## Credits

Brand marks come from [simple-icons](https://simpleicons.org) (CC0). The trademarks belong
to their owners and appear here only to identify who made each model.

## Viewing locally

The page reads its data from a `<script>` tag, not `fetch`, so opening `index.html`
from disk works without a server.
