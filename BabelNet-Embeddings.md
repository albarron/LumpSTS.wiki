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

## Corpora Statistics

    $ wc -lw corpusAll.ar.*
       49.921.344    937.280.851 corpusAll.ar.b
       49.921.344  1.692.182.466 corpusAll.ar.w

    $ wc -lw corpusAll.es.*
       33.366.328    387.911.388 corpusAll.es.b
       33.366.328    887.784.309 corpusAll.es.w

### Subcorpora 

**Arabic**

    $ wc -l *.ar.wplb

         90.544 ar-en/IWSLT11.TALK.train.ar-en.ar.wplb
      9.668.007 ar-en/MultiUN.ar-en.clean.ar.wplb
      9.974.092 ar-es/MultiUN.ar-es.clean.ar.wplb
         83.187 ar-en/newsCommentary11.ar-en.ar.wplb
         78.074 ar-es/newsCommentary11.ar-es.ar.wplb

    *26.281.163 ar/gigawordRaw.txt.wpl
     26.281.573 ar/gigawordRaw.txt.wplb

      3.745.867 ar/WP.ar.wplb

**Spanish**

    $ wc -l *.ar.wplb

      11.196.913 es-en/undoc.2000.es-en.es.wplb
       1.845.286 es-en/commoncrawl.es-en.es.wplb
         238.872 es-en/newsCommentary11.en-es.es.wplb

      20.085.257 es/WP.es.wplb
      TODO: add gigaword

## ID extraction

For a given lemma with a given PoS, we select the BabelNet ID as the first ID according to its sorting:

"(1) puts WordNet synsets first; (2) sorts WordNet synsets based on the sense number of a specific input word; (3) sorts Wikipedia synsets lexicographically based on their main sense"

## Word Embeddings

#### All

#### Arabic

BabelNet IDs

    Vocab size: 50.887
    Words in train file: 987.237.785

Tokens

    Vocab size: 1.409.853
    Words in train file: 1.735.766.701

#### English

#### Spanish



## Detected problems in current experiments:

**Ar**: For punctuation and some numbers non-splitted from text 

    16:33:42.900 [main] WARN  DataProcessor - Factor 3 coundn't be found for token ‪'‬
    16:33:42.900 [main] WARN  DataProcessor - Factor 2 coundn't be found for token ‪'‬
    16:33:42.900 [main] WARN  DataProcessor - Factor 1 coundn't be found for token ‪'‬


**En**: _n't_ is used as negation particle, but the tokeniser is tokenising it as _don 't_ -> _'t_ is always negation?


**Ar**:
Some lines are splitted. Only in these cases of gigaWord
 
    node318:~/semeval/data/generic/ar/part3> wc -l *b

    100072 x00003b
    100120 x00004b
    100114 x00005b
    100096 x00006b
    100006 x00007b
    100000 x00008b
    100000 x00009b
