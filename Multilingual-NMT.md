## System

Multilingual NMT based on Google's MNMT [1] and using Nematus software [2]. Some modifications have been done to Nematus in order to deal with huge corpora and extract the context vectors from the encoder.

* Languages for engine 1: {Ar, En, Es} -- {Ar, En, Es}

* Languages for engine 2: {Ar, Bn, En, Es} -- {Ar, En, Es}


### Configurations

| System | Factor | Embeddings | Hidden units | Minibatch | VocE1  | VocE2  | BPE (+) |
| ------ | ------ | ---------- | ------------ |   ------  | -----  | -----  | ------  |
| W1     | word   | 512        | 1024         |       80  |  60K   |  70K   |  2K     |
| W2*    | word   | 512        | 1024         |      200  |  60K   |  70K   | 2K     |
| L      | lemma  | 512        | 1024         |       80  |  60K   |  70K   | 2K     |

!* This size of minibatch cannot run in the GPU now

* Learning rate 0.0001
* Adadelta optimisation
* No drop-out

## Corpus pre-processing

* Data is tokenised and lemmatised by the Annotator class  
* For engine 2, babelNet senses are extracted with the DataIDAnnotator class
* Lowercased
* Include <2target> tag for multilinguality
* Keep only sentences shorter than 50 words
* Preshuffle


## Size of the parallel corpus of engine 1
    $ wc -lw multiLingual50.*
       55.390151  1.268.675.322 multiLingual50shuf.l.L1
       55.390151  1.216.407.746 multiLingual50shuf.l.L2
       55.386722  1.268.987.143 multiLingual50shuf.w.L1
       55.386722  1.216.716.745 multiLingual50shuf.w.L2

    $ wc -lw multiLingual.*
       66.341.946  1.958.753.999 multiLingual.l.L1
       66.341.946  1.892.412.053 multiLingual.l.L2
       66.341.946  1.959.439.569 multiLingual.w.L1
       66.341.946  1.893.097.623 multiLingual.w.L2
      (The number of words and lemmas differ, should we worry?!)

## Size of the parallel corpus of engine 2

    $ wc -lw multiInterLingua50shuf.*
       67.761.548  1.417.951.829 multiInterLingua50shuf.l.L1
       67.761.548  1.464.522.584 multiInterLingua50shuf.l.L2
       67.758.119  1.418.263.650 multiInterLingua50shuf.w.L1
       67.758.119  1.464.831.581 multiInterLingua50shuf.w.L2


## Subcorpora Engine 1

    $ wc -lw ar-en/*wpl   
        9668007   208494262 ar-en/MultiUN.ar-en.clean.ar.wpl
        9668007   272120040 ar-en/MultiUN.ar-en.clean.en.wpl
          83187     5031529 ar-en/newsCommentary11.ar-en.ar.wpl
          83187     4420062 ar-en/newsCommentary11.ar-en.en.wpl
          90542     1235359 ar-en/IWSLT11.TALK.train.ar-en.ar.wpl
          90542     1738918 ar-en/IWSLT11.TALK.train.ar-en.en.wpl
       19683472   493040170 total
     (TODO actualise Arabic numbers)

    $ wc -lw ar-es/*wpl
        9974092   210608030 ar-es/MultiUN.ar-es.clean.ar.wpl
        9974092   313328456 ar-es/MultiUN.ar-es.clean.es.wpl
          78074     4734224 ar-es/newsCommentary11.ar-es.ar.wpl
          78074     4681099 ar-es/newsCommentary11.ar-es.es.wpl
       20104332   533351809 total
       (we use a part of NC, 4000 lines, for validation/test)
       (TODO actualise Arabic numbers)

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

### Additionaly, for Engine 2

    $ wc -lw WP* MultiUN.ar-en.clean.ar.* 
        3.745.867    41.295.224 WP.ar.b
        3.745.867    76.051.855 WP.ar.l
        3.745.867    76.051.855 WP.ar.w
        9.668.007   133.663.519 MultiUN.ar-en.clean.ar.b
        9.668.007   243.391.815 MultiUN.ar-en.clean.ar.l
        9.668.007   243.391.815 MultiUN.ar-en.clean.ar.w.


## Validation set

**Engine 1**

    $ wc -lw multiLingual.dev.shuf50.?.??
       5033   108995 multiLingual50shuf.dev.l.L1
       5033   104302 multiLingual50shuf.dev.l.L2
       5023   108844 multiLingual50shuf.dev.w.L1
       5023   104107 multiLingual50shuf.dev.w.L2

    $ wc -lw corpus.val.*
       7000   246042 corpus.val.l.L1
       7000   239042 corpus.val.l.L2
       7000   246505 corpus.val.w.L1
       7000   239505 corpus.val.w.L2

**Engine 2**

    $ wc -lw multiInterLingua50shuf.dev.?.L?
       6360  145305 multiInterLingua50shuf.dev.l.L1
       6360  126351 multiInterLingua50shuf.dev.l.L2
       6350  130893 multiInterLingua50shuf.dev.w.L1
       6350  140417 multiInterLingua50shuf.dev.w.L2


### Subsets
    $ wc -lw *
       1000   69415 corpus.dev.ar2es.ar.l
       1000   69583 corpus.dev.ar2es.ar.w
       1000   59195 corpus.dev.ar2es.es.l
       1000   59195 corpus.dev.ar2es.es.w
       1000   68415 corpus.dev.es2ar.ar.l
       1000   68583 corpus.dev.es2ar.ar.w
       1000   60195 corpus.dev.es2ar.es.l
       1000   60195 corpus.dev.es2ar.es.w
       1000   21717 DTIRR-july-14.dev.ar2en.ar.l
       1000   22012 DTIRR-july-14.dev.ar2en.ar.w
       1000   24336 DTIRR-july-14.dev.ar2en.en.l
       1000   24336 DTIRR-july-14.dev.ar2en.en.w
       1000   20717 DTIRR-july-14.dev.en2ar.ar.l
       1000   21012 DTIRR-july-14.dev.en2ar.ar.w
       1000   25336 DTIRR-july-14.dev.en2ar.en.l
       1000   25336 DTIRR-july-14.dev.en2ar.en.w
       1500   31901 newstest2012.dev.tc.en.l
       1500   33401 newstest2012.dev.tc.en.l2es
       1500   31901 newstest2012.dev.tc.en.w
       1500   33401 newstest2012.dev.tc.en.w2es
       1500   34478 newstest2012.dev.tc.es.l
       1500   35978 newstest2012.dev.tc.es.l2en
       1500   34478 newstest2012.dev.tc.es.w
       1500   35978 newstest2012.dev.tc.es.w2en

       tail -1500 gigawordRaw.txt.b > GWwbn.dev.b
       tail -1500 gigawordRaw.txt.l > GWwbn.dev.l
       tail -1500 gigawordRaw.txt.w > GWwbn.dev.ar
       1500   47961 GWwbn.dev.ar
       1500   28789 GWwbn.dev.b
       1500   47961 GWwbn.dev.l

## Questions

* We are using BPE. What happens with the segmentation on BabelNet Ids?

## References

*[1]* Johnson, M., Schuster, M., Le, Q. V., Krikun, M., Wu, Y., Chen, Z., Thorat, N., Viégas, F., Wattenberg, M., Corrado, G., Hughes, M., and Dean, J. (2016). Google’s Multilingual Neural Machine Translation  System: Enabling Zero-Shot Translation. ArXiv e-print CoRR/abs/1611.04558

*[2]* Sennrich, Rico, Haddow, Barry, Birch, Alexandra (2016). Edinburgh Neural Machine Translation Systems for WMT 16, Proc. of the First Conference on Machine Translation (WMT16). Berlin, Germany