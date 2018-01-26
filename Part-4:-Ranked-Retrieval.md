The starter code for this part is located in `part_4/`

## Introduction

The goal of this part is to perform vector space (ranked) retrieval on the web document collection we built in part 2. You will support bag of work queries for various TF_IDF weighting schemes.

If you are unfamiliar with TF_IDF weighting we highly suggest you read this simple breakdown of the metric and its importance. http://www.tfidf.com/

## Details

You will implement a vector space retrieval model to enable you to search through the cache of clean text/.html pages.

To do this you will compute the tf-idf weighting for each term in each document. There are many python libraries that can compute this for you (http://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html) however for educational purposes i'd highly suggest that you try can compute this yourself. For reference this is a simple tutorial for computing tf-idf which you can use as a reference (https://stevenloria.com/tf-idf/). 

Before you compute the tf-idf weight for each document you will need to construct a matrix (2-d array) where each row in the matrix is a document and each column is the term frequency or a term. So say their are 100 unique words that occur in your corpus of 10 documents then the matrix will be 10 X 100. Then you will compute the tf-idf for each token in each document so that now your matrix will be document by term tf-idf. 

Now to produce a ranked list of webpages for a query you will also need to compute the tf-idf for you query by transforming the query into a vector (list) equal in length to each document vector. So if each document is say represented by a vector of 100 length (since their are 100 terms in the corpus) then the query will also be of 100 length. Now you will compute the same tf-idf on your query. To compute the similarity between the query and each document you will use the cosine similarity metric. For a great breakdown and implementation of cosine similarity check you http://masongallo.github.io/machine/learning,/python/2016/07/29/cosine-similarity.html. Now you should be able to display a list of websites ranked by cosine similarity. 

## Validation

Once the solution for this part has been posted we will post our results for a number of example queries so that you can compare the results from your system.  