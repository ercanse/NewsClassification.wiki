Welcome to the NewsClassification wiki!

## Project overview
NewsClassification is a machine learning project in Python for predicting the popularity of news articles, expressed in number of comments.<br/>
The news site used is [nu.nl](http://www.nu.nl), the most visited news site in the Netherlands.<br/>
Scraping is done with the `lxml` library, text preprocessing with `NLTK` and machine learning with `scikit-learn`.

## Details
The project consists of three main parts:
* **Collecting**
 * Scrape news articles using `lxml`
 * For scraped articles older than a day, get the number of comments it has received by then
* **Preprocessing**
 * Convert all text to lowercase
 * Remove punctuation marks
 * Remove stopwords using `NLTK`
* **Learning**
 * [Document classification](https://github.com/S-Ercan/CrackedML/wiki/Document-classification)

## Results
See [Results](https://github.com/S-Ercan/CrackedML/wiki/Document-classification) for an overview of the results achieved.<br />
Currently, the multinomial Naive Bayes classifier can classify slightly more than 50% of the articles correctly.