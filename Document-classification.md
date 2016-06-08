## Details
* When number of preprocessed articles reaches a certain amount, archive dump of database.
* Create vocabulary _V_: set of all words making up all articles, save to database.
* Divide number of comments over five target classes (from 'very low' to 'very high').<br/>
Each class should contain an approximately equal number of articles to help keep the datasets balanced.
* Create feature vectors for all articles, save to database.<br/>
The _i-th_ element in article _a_'s feature vector contains the number of occurrences in _a_ of the _i-th_ word in _V_.
* Train a multinomial Naive Bayes classifier on the dataset and evaluate it using cross-validation.

## Techniques
* [Naive Bayes](https://github.com/S-Ercan/CrackedML/wiki/Naive-Bayes)

## Resources
* [Cross-validation](https://www.quora.com/Should-I-split-my-data-to-train-test-split-or-train-validation-test-subset)
* [K-fold cross validation](http://www.openml.org/a/estimation-procedures/1)
* [Cross-validation in scikit-learn](http://scikit-learn.org/stable/modules/cross_validation.html)
* [Fixed validation set](http://stackoverflow.com/questions/13610074/is-there-a-rule-of-thumb-for-how-to-divide-a-dataset-into-training-and-validatio)