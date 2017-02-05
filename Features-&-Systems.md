## Features

### General Features   L1-L2.0.1-[NAME]

* Binary source/target language identifiers ar/en/es/tr?. We neglect tr. 6 binary features in the order mentioned here; 3 for source, 3 for target (e.g., 0,1,0,1,0,0 means an en-ar pair)
* Number of source tokens
* Number of target tokens
* Length factor

### _Standard_ Features    L1-L2.0.2-[NAME]

* char 2-grams
* char 3-grams
* char 4-grams
* char 5-grams
* cognates

### ESA/CL-ESA Related    L1-L2.0.3-[NAME]

* CL-ESA/ESA (not implemented for Turkish)

### NMT Related    L1-L2.0.4-[NAME]

* context vectors with words  (interlingua for Turkish not finished)
* context vectors with lemmas   (interlingua for Turkish not finished)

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
* context vectors with words 
* context vectors with lemmas
* embeddings with the vocabulary (ids) from all the languages 
* embeddings with the vocabulary (ids) from the languages involved 
* standard word embeddings

## Combinations and Permutations of characteristics

* Similarity measure
   1. Only cosine
   2. Four measures: cosine/jaccard/KL/JS  (implemented for 4-NMT and 5-BN families)

* Translations. Features coming from:
   1. Only original sentences (families 1-5)
   2. Only monolingual pairs  (NO)
   3. Original sentences complemented with extended features from the monolingual pair (families 1-6)

* ML algorithm
   1. XGBoost
   2. SVM 
   3. Ensemble (Need more data!!)

## Systems

* System "Ready" 

  All families, with and without all measures, with and without translations and trained with SVMLight

* System Ongoing

 Everything with XGBoost


* Submission 1

  ?

* Submission 2

  ?

* Submission 3

  ?