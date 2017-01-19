For training purposes, the organisers make available data from previous editions of the task. Here we include an overview.

One can use class `cat.lump.sts2017.dataset.DatasetGenerator` in order to combine the different datasets for a given language (pair). The interactive script allows for selecting the different datasets as well as the number of folds it should generate.

# Arabic

Only training for 2017 is available:

* MSRpar
* MSRvid 
* SMTeuroparl

# English

## SemEval 2012 Task 6

### Training

The relative path  is `semeval2017/task1/previous_years/sts2012/training `
Files: 

* pearson.pl; evaluation script

Tab-separated input files with ids and sentence pairs
* STS.input.MSRpar.txt            
* STS.input.MSRvid.txt  
* STS.input.SMTeuroparl.txt 

Tab-separated gold standard
* STS.gs.MSRpar.txt
* STS.gs.MSRvid.txt
* STS.gs.SMTeuroparl.txt

Tab-separated sample output
* STS.output.MSRpar.txt

### Test
The relative path  is `semeval2017/task1/previous_years/sts2012/test-gold`
Files: 

Tab-separated input files with sentence pairs
*  STS.input.MSRpar.txt
*  STS.input.MSRvid.txt
*  STS.input.SMTeuroparl.txt
*  STS.input.surprise.OnWN.txt
*  STS.input.surprise.SMTnews.txt

Tab-separated gold standard files
*  STS.gs.MSRpar.txt
*  STS.gs.MSRvid.txt
*  STS.gs.SMTeuroparl.txt
*  STS.gs.surprise.OnWN.txt
*  STS.gs.surprise.SMTnews.txt

Tab-separated gold standard file (concatenation of the five above)
*  STS.gs.ALL.txt

## *SEM 2013 Shared Task: STS. Core task

Only test partition is provided. The relative path is `semeval2017/task1/previous_years/sts2013/core_task/test-gs`

Evaluation script for a single dataset, all datasets, and data integrity script
*  correlation.pl                  
*  correlation-all.pl              
*  correct-output.pl

Tab-separated sample input file with sentence pairs
*  STS.input.headlines.txt         
*  STS.input.OnWN.txt
*  STS.input.FNWN.txt
*  STS.input.SMT.txt              

Due to licensing issues, SMT.input.txt is not available (in LDC).

Tab-separated sample gold standard
*  STS.gs.headlines.txt            
*  STS.gs.OnWN.txt
*  STS.gs.FNWN.txt
*  STS.gs.SMT.txt

Tab-separated sample output
*  STS.output.headlines.txt    

## SemEval 2014 Task 10

The relative path is `semeval2017/task1/previous_years/sts2014/english/sts-en-test-gs-2014`

Evaluation script
* correlation-noconfidence.pl     

Previous years (I moved it to folder `previous`)

Train and test data for sts 2012; test for sts 2013
*  sts2012-train.tgz
*  sts2012-test.tgz
*  sts2013-test.tgz

All these folders include the gold labels for all the partitions.

Gold standard files
*  STS.gs.image.txt
*  STS.gs.OnWN.txt
*  STS.gs.tweet-news.txt
*  STS.gs.deft-news.txt
*  STS.gs.deft-forum.txt
*  STS.gs.headlines.txt

Tab separated input file with sentence pairs
*  STS.input.image.txt             
*  STS.input.OnWN.txt
*  STS.input.tweet-news.txt
*  STS.input.deft-news.txt
*  STS.input.deft-forum.txt
*  STS.input.headlines.txt

Tab separated sample output file with sentence pairs

* STS.output.headlines.en.txt 

## 2015 THIS IS PENDING; THERE IS A MESS IN THE DATA
Gold standard files
* STS.gs.answers-forums.txt
* STS.gs.answers-students.txt
* STS.gs.belief.txt
* STS.gs.headlines.txt
* STS.gs.images.txt

Tab separated input file with sentence pairs
* STS.input.answers-forums.txt
* STS.input.answers-students.txt
* STS.input.belief.txt
* STS.input.headlines.txt
* STS.input.images.txt

## 2016 

Only test provided. 

Gold files:
* STS2016.gs.answer-answer.txt     
* STS2016.gs.headlines.txt         
* STS2016.gs.plagiarism.txt
* STS2016.gs.postediting.txt
* STS2016.gs.question-question.txt

Text files:
* STS2016.input.answer-answer.txt     
* STS2016.input.headlines.txt         
* STS2016.input.plagiarism.txt
* STS2016.input.postediting.txt
* STS2016.input.question-question.txt

# Spanish

## SemEval 2014 Task 10

Gold standard files
* STS.gs.news.txt             
* STS.gs.wikipedia.txt

**We remap the [0,4] range to [0,5]**

Test input file with tab-separated sentence pairs
*  STS.input.news.txt
*  STS.input.wikipedia.txt

Tab-separated sample output file
*  STS.output.wikipedia.txt

## SemEval-2015 Task 2

The training/dev files are those from 2014. 

The test set includes the gold labels. It is in `sts2015/spanish`:
* STS.input.newswire.txt, STS.gs.newswire.txt
* STS.input.wikipedia.txt, STS.gs.wikipedia.txt    

**We remap the [0,4] range to [0,5]**

# English-Arabic

Only training data is available from the 2017 edition:

* MSRpar
* MSRvid
* SMTeuroparl

# English-Spanish

Both 2016 and 2017 include data:

 2017
 * STS.input.en-es.train.txt
 
 2016
 * STS.input.multi.txt
 * STS.input.multisource.txt
 * STS.input.news.txt

Nevertheless, not gold annotation exists for multi. 


TODO See SemEval 2016 

# SemEval 2016 Task 1

Here, where we have CL for the first time, the format changes completely. Folders are different, files are not only tab-separated pairs, and gold files don't have an entry for every line (apparently).

`sts2015-en-post/data`
It includes folders clean, filter, gs and raw. The latter seems to have the same format as in previous years; gs includes gold standards (the number of lines in these two files matches). 