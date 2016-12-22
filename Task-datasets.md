For training purposes, the organisers make available data from previous editions of the task. Here we include an overview.

# SemEval 2012 Task 6

Only texts in English are included. 

## Training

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

## Test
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

# *SEM 2013 Shared Task: STS

## Core task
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

# SemEval 2014 Task 10

## English

## Spanish    