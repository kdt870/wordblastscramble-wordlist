# Word Blast Scramble: word rarity tiers

The list of words the game Word Blast Scramble accepts, each with the rarity tier
that sets its score multiplier. Dictionary version `2026.11-proto1`,
168,351 words.

## Files

- `rarity-tiers.tsv`: one word per line, `word<TAB>tier`, lowercase, sorted.
- `LICENSE.md`: the licence (CC BY-SA 4.0).

## How it was made

1. Words come from ENABLE (public domain), 2 to 15 letters, with offensive words
   removed using the List of Dirty, Naughty, Obscene, and Otherwise Bad Words
   (CC BY 4.0) and the game's own extra block and allow lists.
2. Each word's English frequency was looked up in wordfreq 3.1.1
   as a Zipf value (`zipf_frequency(word, "en")`; 0 when wordfreq does not know it).
3. A plural or other simple inflection (-s, -es, -ies, -ed, -er, -est, -ing, -ly)
   of a better-known word in the list uses that word's Zipf value minus
   0.5 instead, if that is higher, but reaches no tier above
   `uncommon` that way. So `revenging` follows `revenge`.
4. The Zipf value was bucketed into a tier:

| Tier | Zipf at least | Words |
|---|---|---|
| `common` | 3.5 | 12,741 |
| `uncommon` | 2.5 | 36,629 |
| `rare` | 1.5 | 38,927 |
| `legendary` | 0.0 | 80,054 |

## Attribution

Word frequencies from wordfreq by Robyn Speer, CC BY-SA 4.0
(https://github.com/rspeer/wordfreq). Offensive-word filter based on the List of
Dirty, Naughty, Obscene, and Otherwise Bad Words, CC BY 4.0. Word list based on
ENABLE (public domain).

## Licence

CC BY-SA 4.0. See `LICENSE.md`. You may share and adapt this list, including
commercially, if you give credit and share your adaptations under the same licence.
