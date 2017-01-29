## Features

### General Features   L1-L2.0.1-[NAME]

* Binary source language identifiers ar/en/es/tr?. We neglect tr. 6 binary features in the order mentioned here; 3 for source, 3 for target (e.g., 0,1,0,1,0,0 means an en-ar pair)
* Binary target language identifiers ar/en/es/tr?
* Number of source tokens
* Number of target tokens
* length factor
* Source quality (original/MT) -- NO if we join features from real sentences and translations (possibly best performace)
* Target quality (original/MT) -- NO if we join features from real sentences and translations (possibly best performace)

### _Standard_ Features    L1-L2.0.2-[NAME]

* char 2-grams
* char 3-grams
* char 4-grams
* char 5-grams
* cognates

### ESA/CL-ESA Related    L1-L2.0.3-[NAME]

* CL-ESA/ESA

### NMT Related    L1-L2.0.4-[NAME]

* context vectors with words
* context vectors with lemmas

### BabelNet Related    L1-L2.0.5-[NAME]

* embeddings with the vocabulary (ids) from all the languages
* embeddings with the vocabulary (ids) from the languages involved

### Equivalents for monolingual (translated) texts    L1-L2.0.6-[NAME]

* char 2-grams
* char 3-grams
* char 4-grams
* char 5-grams
* cognates
* length factor
* esa
* context vectors with words (TODO)
* context vectors with lemmas (TODO)
* embeddings with the vocabulary (ids) from all the languages (TODO)
* embeddings with the vocabulary (ids) from the languages involved (TODO)

## Combinations and Permutations of characteristics

* Similarity measure
   1. Only cosine
   2. Four measures: cosine/jaccard/KL/JS  (TODO partly)

* Translations. Features coming from:
   1. Only original sentences
   2. Only monolingual pairs  (TODO)
   3. Original sentences complemented with extended features from the monolingual pair (TODO)

* ML algorithm
   1. XGBoost
   2. SVM (TODO?)
   3. Ensemble (TODO?)

## Systems

* System "Ready" 

  All measures with cosine similarity, without translations and trained with XGBoost

* Submission 1

  ?

* Submission 2

  ?

* Submission 3

  ?