## System

Multilingual NMT based on Google's MNMT [1] and using Nematus software [2]. Some modifications have been done to Nematus in order to deal with huge corpora.

### Configurations

| System | Factor | Embeddings | Hidden units | Minibatch |
| ------ | ------ | ---------- | ------------ |   ------  | 
| W1     | word   | 512        | 1024         |       80  |
| W2*    | word   | 512        | 1024         |      200  |
| L      | lemma  | 512        | 1024         |       80  |

!* This size of minibatch cannot run in the GPU now

## Corpus pre-processing

* Data is tokenised by the Annotator class  
* Lowercased
* Include <2target> tag for multilinguality
* Keep only sentences shorter than 50 words


## Size of the parallel corpus
    $ wc -lw multiLingual50.*
       55.080.757  1.192.601.450 multiLingual50.l.L1
       55.080.757  1.144.014.512 multiLingual50.l.L2
       55.576.940  1.230.699.729 multiLingual50.w.L1
       55.576.940  1.179.066.675 multiLingual50.w.L2

    $ wc -lw multiLingual.*
       66.160.862  1.834.721.800 multiLingual.l2L2.L1
       66.160.862  1.768.560.938 multiLingual.l.L2
       66.160.862  1.884.899.548 multiLingual.w2L2.L1
       66.160.862  1.818.738.686 multiLingual.w.L2
      264.643.448  7.306.920.972 total
      (The number of words and lemmas differ, should we worry?!)



### Subcorpora
    $ wc -lw ar-en/*wpl   
        9668007   208494262 ar-en/MultiUN.ar-en.clean.ar.wpl
        9668007   272120040 ar-en/MultiUN.ar-en.clean.en.wpl
          83187     5031529 ar-en/newsCommentary11.ar-en.ar.wpl
          83187     4420062 ar-en/newsCommentary11.ar-en.en.wpl
          90542     1235359 ar-en/IWSLT11.TALK.train.ar-en.ar.wpl
          90542     1738918 ar-en/IWSLT11.TALK.train.ar-en.en.wpl
       19683472   493040170 total

    $ wc -lw ar-es/*wpl
        9974092   210608030 ar-es/MultiUN.ar-es.clean.ar.wpl
        9974092   313328456 ar-es/MultiUN.ar-es.clean.es.wpl
          78074     4734224 ar-es/newsCommentary11.ar-es.ar.wpl
          78074     4681099 ar-es/newsCommentary11.ar-es.es.wpl
       20104332   533351809 total
       (we need a part of this one, 4000 lines, for validation/test)

    $ wc -lw es-en/*wpl  --VERSION 1
        1845286    46843326 es-en/commoncrawl.es-en.en.wpl
        1845286    49522218 es-en/commoncrawl.es-en.es.wpl
        2007758    55730218 es-en/europarlv7.en-es.en.wpl
        2007758    58316338 es-en/europarlv7.en-es.es.wpl
         238872     6237239 es-en/newsCommentary11.en-es.en.wpl
         238872     6985735 es-en/newsCommentary11.en-es.es.wpl
         117862     3251620 es-en/scielo.en-es.bio.en.wpl
         117862     3382427 es-en/scielo.en-es.bio.es.wpl
         558714    14379660 es-en/scielo.en-es.health.en.wpl
         558714    15030728 es-en/scielo.en-es.health.es.wpl
       11196913   320052711 es-en/undoc.2000.es-en.en.wpl
       11196913   366166833 es-en/undoc.2000.es-en.es.wpl
       31930810   945899053 total

    $ wc -lw es-en/*wpl  --VERSION 2: with undersampling
       11196913   320052711 es-en/undoc.2000.es-en.en.wpl
       11196913   366166833 es-en/undoc.2000.es-en.es.wpl
         238872     6237239 es-en/newsCommentary11.en-es.en.wpl
         238872     6985735 es-en/newsCommentary11.en-es.es.wpl
        1845286    46843326 es-en/commoncrawl.es-en.en.wpl
        1845286    49522218 es-en/commoncrawl.es-en.es.wpl
       26562142   795808062 total

## Validation set
    $ wc -lw multiLingual.dev.shuf50.?.??
       5209  115473 multiLingual.dev.shuf50.l.L1
       5209  110467 multiLingual.dev.shuf50.l.L2
       5185  116045 multiLingual.dev.shuf50.w.L1
       5185  111048 multiLingual.dev.shuf50.w.L2

    $ wc -lw multiLingual.dev.*
       7000  232666 multiLingual.dev.l2L2.L1
       7000  225666 multiLingual.dev.l.L2
       7000  241120 multiLingual.dev.w2L2.L1
       7000  234120 multiLingual.dev.w.L2

### Subsets
    $ wc -lw *
       1000   56238 dev.ar2es.ar.l2es
       1000   62574 dev.ar2es.ar.w2es
       1000   59195 dev.ar2es.es.l
       1000   59195 dev.ar2es.es.w
       1000   55238 dev.es2ar.ar.l
       1000   61574 dev.es2ar.ar.w
       1000   60195 dev.es2ar.es.l2ar
       1000   60195 dev.es2ar.es.w2ar
       1000   18244 DTIRR-june-04.dev.ar.l
       1000   19244 DTIRR-june-04.dev.ar.l2en
       1000   20362 DTIRR-june-04.dev.ar.w
       1000   21362 DTIRR-june-04.dev.ar.w2en
       1000   26610 DTIRR-june-04.dev.en.l
       1000   27610 DTIRR-june-04.dev.en.l2ar
       1000   26610 DTIRR-june-04.dev.en.w
       1000   27610 DTIRR-june-04.dev.en.w2ar
       1500   31901 newstest2012.dev.tc.en.l
       1500   33401 newstest2012.dev.tc.en.l2es
       1500   31901 newstest2012.dev.tc.en.w
       1500   33401 newstest2012.dev.tc.en.w2es
       1500   34478 newstest2012.dev.tc.es.l
       1500   35978 newstest2012.dev.tc.es.l2en
       1500   34478 newstest2012.dev.tc.es.w
       1500   35978 newstest2012.dev.tc.es.w2en

### References

*[1]* Johnson, M., Schuster, M., Le, Q. V., Krikun, M., Wu, Y., Chen, Z., Thorat, N., Viégas, F., Wattenberg, M., Corrado, G., Hughes, M., and Dean, J. (2016). Google’s Multilingual Neural Machine Translation  System: Enabling Zero-Shot Translation. ArXiv e-print CoRR/abs/1611.04558

*[2]* Sennrich, Rico, Haddow, Barry, Birch, Alexandra (2016). Edinburgh Neural Machine Translation Systems for WMT 16, Proc. of the First Conference on Machine Translation (WMT16). Berlin, Germany