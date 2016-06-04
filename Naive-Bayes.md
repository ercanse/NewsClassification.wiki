'Bag-of-words' approach.
Need to create a dictionary (or vocabulary) - the set of all words in all documents in the dataset.

### Multinomial Naive Bayes

#### Algorithm
    # Create vocabulary
    Go through all articles and create a set of all words occurring in them
    Result: list V of terms sorted alphabetically
    # Express articles as feature vectors
    For each article a:
        Create dictionary
            Keys are terms in V
            Values are how much each term occurs in a
    # Train multinomial NB using these vectors
    Load list of popularity classes (very low, low, medium, high, very high)
    Use MultinomialNB from scikit-learn to fit feature vectors to classes
    # Store model
    # Use model for prediction

Resources:
* http://www.cs.waikato.ac.nz/ml/publications/2004/kibriya_et_al_cr.pdf
* http://koasas.kaist.ac.kr/bitstream/10203/16860/1/some%20effective%20techniques%20for%20naive%20bayes%20text%20classification.pdf
* http://www.cs.cmu.edu/~knigam/papers/multinomial-aaaiws98.pdf
* https://en.wikipedia.org/wiki/Naive_Bayes_classifier#Multinomial_naive_Bayes
* http://scikit-learn.org/stable/modules/naive_bayes.html#multinomial-naive-bayes
* http://scikit-learn.org/stable/modules/cross_validation.html