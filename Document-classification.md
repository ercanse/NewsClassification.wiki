## Preprocessing
* To lowercase
* Remove punctuation
* Remove stopwords using NLTK

## Details
When number of preprocessed articles reaches a certain amount, archive dump of database.<br/>
Create vocabulary: set of all words making up all articles, save to database.<br/>
Divide number of comments over five target classes, save to database.<br/>
Create feature vectors for all articles, save to database.<br/>
Train model, store as pickle file.

## Techniques
* [Naive Bayes](https://github.com/S-Ercan/CrackedML/wiki/Naive-Bayes)

## Resources
* [Cross-validation](https://www.quora.com/Should-I-split-my-data-to-train-test-split-or-train-validation-test-subset)
* [K-fold cross validation](http://www.openml.org/a/estimation-procedures/1)
* [Cross-validation in scikit-learn](http://scikit-learn.org/stable/modules/cross_validation.html)
* [Fixed validation set](http://stackoverflow.com/questions/13610074/is-there-a-rule-of-thumb-for-how-to-divide-a-dataset-into-training-and-validatio)