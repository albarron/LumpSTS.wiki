# Multilingual NMT characteristics

## Size of the parallel corpus:

    $ wc -lw ar-en/*wpl
        9668007   208494262 ar-en/MultiUN.ar-en.clean.ar.wpl
        9668007   272120040 ar-en/MultiUN.ar-en.clean.en.wpl
          83187     5031529 ar-en/newsCommentary11.ar-en.ar.wpl
          83187     4420062 ar-en/newsCommentary11.ar-en.en.wpl
       19502388   490065893 total

    $ wc -lw ar-es/*wpl
        9974092   210608030 ar-es/MultiUN.ar-es.clean.ar.wpl
        9974092   313328456 ar-es/MultiUN.ar-es.clean.es.wpl
          78074     4734224 ar-es/newsCommentary11.ar-es.ar.wpl
          78074     4681099 ar-es/newsCommentary11.ar-es.es.wpl
       20104332   533351809 total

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


## Corpus pre-processing

* Data is tokenised by the Annotator class  
* Lowercased
* Include <2target> tag for multilinguality

