
The starter code for this part is located in [`part_1/TextProcessor.py`](/lwaldner/IthacaAIWG_BeginnerProject/blob/master/part_1/TextProcessor.py).

### Introduction

One challenge every information retrieval system faces is processing unstructured data (HTML, documents, images, etc.) into structured data. In this part we will build a python class that will process HTML pages into a structured format. 

Specifically our python class will do the following:

1. Download a webpage 
2. Strip HTML/CSS and JS from the page
3. Perform text-preprocessing
    a. Remove **most** punctuation
    b. Lowercasting
    c. Stemming/Lemmatization 
4. Find number of unique tokens and compute other summary statistics 

### Details

Using the starting class located at `part_1/TextProcessor.py` we will write the following methods:

##### `TextProcessor.fetch(url)`

    Input: URL of a webpage
    Output: Tuple of page title and a list of tokens

    This method will download a web page, parse out all HTML, CSS and JS, tokenize and return the processed 
    data. 

    Hint: Use requests to download a webpage. Then use BeautifulSoup4 
    (https://www.crummy.com/software/BeautifulSoup/) to parse the HTML. Remove punctuation (try RegEx) and break 
    text into tokens. 

##### `TextProcessor.lower(tokens)`

    Input: List of tokens
    Output: List of lowercase tokens

    This method will return a list of lowercase tokens. 

##### `TextProcessor.stem(tokens)`

    Input: List of tokens
    Output: List of stemmed tokens 

    This function applies a stemming algorithm to each token in the input list. You are free to use any stemming 
    algorithm however it is suggested to use an implementation of the Porter Stemmer algorithm. 

    Hint: The NLTK library (included in Anaconda) has an implementation of the Porter Stemmer in addition to 
    other stemming algorithms. See http://www.nltk.org/howto/stem.html

##### `TextProcessor.getTerms(tokens)`

    Input: List of tokens
    Output: List of unique tokens sorted by frequency

    This function finds all of the unique tokens in the input list and returns them sorted by how often they 
    appear in the input list. 

    You are also encouraged to write any other helper functions you may find helpful. 

### Additional Challenges 

1. Since this code will be processing large amounts of data runtime complexity is a concern. One challenge is to complete this part without using any for-loops or list comprehension methods. To do this it is encouraged to use NumPy arrays and operations which perform list operations using transpiled c code. Numpy is included with Anaconda and docs can be found [here](https://docs.scipy.org/doc/numpy-1.14.0/reference/).  

### Resources

This part covers many of the concepts in chapter 3 of the NLTK book. In addition the NLTK book offers an introduction to many of the methods of processing text in python. For examples of how to perform many of the tasks in this part feel free to reference the NLTK book [here](http://www.nltk.org/book/ch03.html). 

### Validation

To ensure you are methods are correct run your code on this article https://www.wired.com/2004/10/tail/. Then compare your results to mine. It's okay if your results differ but they shouldn't be more than a 1 or 200 off of mine.

My results:

```
The Long Tail | WIRED
Number of Tokens: 6525
Number of Terms: 1810
Number of Terms after lowercase: 1664
Number of Terms after Porter Stemmer: 1415
``` 