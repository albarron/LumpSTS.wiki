## Corpora processing

We select words with the following **PoS**:
- Nouns (including NEs and foreign words)
- Adjectives
- Adverbs
- Verbs

(see TODO in Comments)

**Negations**.
We explicitly mark negation particles with a tag NEG.
- Arabic: MadaMira 2.1 PoS tag _part_neg_
- English: _not/n't_
- Spanish: Ancora PoS tag _RN_

**Named Entities**.
At this moment a special treatment introduces too much noise.

## Corpora Statistics

    $ wc -lw corpusAll.all.*
      131.618.743  1.888.675.236 corpusAll.all.b

    $ wc -lw corpusAll.ar.*
       49.921.344    937.280.851 corpusAll.ar.b
       49.921.344  1.692.182.466 corpusAll.ar.w

    $ wc -lw corpusAll.es.*
       33.366.328    387.911.388 corpusAll.es.b
       33.366.328    887.784.309 corpusAll.es.w

    $ wc -lw corpusAll.en.*
       48.331.071    563.373.359 corpusAll.en.b
       48.331.071  1.130.866.613 corpusAll.en.w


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


**English**

    $ wc -l *.en.wplb

      11.196.913 es-en/undoc.2000.es-en.en.wplb 
       1.845.286 es-en/commoncrawl.es-en.en.wplb
         238.872 es-en/newsCommentary11.en-es.en.wplb

      35.050.000 en/WPpart1.en.wplb

      TODO: add WPpart2
      TODO: add gigaword

## ID extraction

For a given lemma with a given PoS, we select the BabelNet ID as the first ID according to its sorting:

"(1) puts WordNet synsets first; (2) sorts WordNet synsets based on the sense number of a specific input word; (3) sorts Wikipedia synsets lexicographically based on their main sense"

## Word Embeddings

In parenthesis I show the sizes of the embeddings used in a previous project to see if the corpus we use is big enough

#### All

BabelNet IDs

    Vocab size: 550.406
    Words in train file: 2.019.574.766

#### Arabic

BabelNet IDs

    Vocab size: 50.887
    Words in train file: 987.237.785

Tokens

    Vocab size: 1.409.853
    Words in train file: 1.735.766.701

#### English

BabelNet IDs

    Vocab size: 410.978
    Words in train file: 611.048.926

Tokens

    Vocab size: 1.144.232 (2.109.305)
    Words in train file: 1.174.279.137 (2.503.857.404)

#### Spanish

BabelNet IDs

    Vocab size: 216.244
    Words in train file: 421.019.836

Tokens

    Vocab size: 913.802 (931.957)
    Words in train file: 916.523.201 (975.069.889)


## Comments/Questions

* We use parallel/comparable corpora whenever is possible. For instance, we have UN corpus in Ar, En and Es used for the embeddings. Should be use different corpora instead?

* We should probably use _Pointwise mutual information_ to detect multiwords expressions before looking for the ID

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
