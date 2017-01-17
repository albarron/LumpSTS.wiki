## Corpora processing

We select words with the following **PoS**:
- Nouns (including NEs and foreign words)
- Adjectives
- Adverbs
- Verbs

**Negations**.
We explicitly mark negation particles with a tag NEG.
- Arabic: MadaMira 2.1 PoS tag _part_neg_
- English: _not/n't_
- Spanish: Ancora PoS tag _RN_

**Named Entities**.
At this moment a special treatment introduces too much noise.

## Corpora 

## ID extraction

For a given lemma with a given PoS, we select the BabelNet ID as the first ID according to its sorting:

"(1) puts WordNet synsets first; (2) sorts WordNet synsets based on the sense number of a specific input word; (3) sorts Wikipedia synsets lexicographically based on their main sense"

## Detected problems in current experiments:

**Ar**: For punctuation and some numbers non-splitted from text 

16:33:42.900 [main] WARN  DataProcessor - Factor 3 coundn't be found for token ‪'‬

16:33:42.900 [main] WARN  DataProcessor - Factor 2 coundn't be found for token ‪'‬

16:33:42.900 [main] WARN  DataProcessor - Factor 1 coundn't be found for token ‪'‬


**En**: _n't_ is used as negation particle, but the tokeniser is tokenising it as _don 't_ -> _'t_ is always negation?

