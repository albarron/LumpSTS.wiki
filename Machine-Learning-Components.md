## General

We use several machine learning algorithms but there is no library with all of them included. So, currently we use:
*  _H2O for Gradient Boosted Machines_ (NOT WORKING)
* xgBoost for Extrem Gradient Boosting
* KeLP for SVMs (NOT WORKING IN THE CLUSTER)
* SVMlight


## Data Formats

H2O expects the input as a csv file with features and scores in the same file. For (my) convenience, the first column contains the response score.

## Characteristics 

* Grid Search for parameter optimisation
* Automatic 10-fold CV