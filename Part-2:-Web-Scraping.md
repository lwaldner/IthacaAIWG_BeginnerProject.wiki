The starter code for this part is located in **Figure out where this will be**

### Introduction

In this part we will build a collection of web pages related each item in a list popular movies, book and artists. We will build this collection using the following algorithm:

1. Given and item (e.g., _Jimi Hendrix_), construct a query (e.g., _"Jimi Hendrix" music_)
2. Use a search engine (e.g. Google) and your query to obtain a list of URLs for the N most relevant web pages according to the search engine. 
3. Download each of the N most relevant web pages and HTTP headers to a local cache.
4. For each of the downloaded web pages strip and tokenize the HTML page, extract the page title and store the resulting tokens in a text file. This step will use the TextProcessor class from part 1. 

### Caching Your Results

We will need to set up a cache so that we will not have to re-download information. Each of the steps above will produce a file output that should be stored in a specific location. 

For this we created the following directory structure located in the `part_2` directory:

    data/item/
    data/raw/
    data/header/
    data/clean/
    data/cache.db

The `item` directory will store lists of various types of items. Feel free to start by looking at the movie.txt, book.txt and music.txt in their respective directories. 

The `raw` directory is for the raw html files. You will also store an associated header file that contains the response from the HTTP request for the web pages. For example, `data/header/1.txt` might look like this:

    Date: Tue, 04 Sep 2012 23:38:53 GMT
    Server: Apache
    Content-Length: 132955
    Content-Type: text/html; charset=UTF-8
    ...

The `clean` directory will contain a list of tokens for each webpage. For example, data/clean/0000001.txt might look like:

    a
    tale
    of
    two
    cities
    wikipedia
    the
    ...

The later parts of this project assume the files are stored in this format. 

Finally, the `cache.db` will contain the mapping between categories-items-urls. You will also store additional information about url such as web address, page title and content-type.

#### Cache DB

We will be using sqlite for our database and the sqlite3 python library. The docs for the sqlite3 library can be found at https://docs.python.org/3.4/library/sqlite3.html.

We also have provided the python file WebDB.py which provides helper functions for interacting with the db. 

#### Cache Regeneration 

At times while working on this project you may find it very very useful to delete your cache. For this reason we highly suggest writing code that can regenerate the directory structure and db file. 

### Meta-Searching

The final step will be to use an existing search engine to collect the top N most relevant webpages for a given item. For now lets use N = 10. You will need to write another class called `MetaSearch` that can be used to manipulate a given search engine. In order to get relevant URL's you will first need to create useful queries. For example:

    "madonna" music
    "a take of two cities" book
    "avatar" movie

Play around with some query templates and see what works well. 

Next you will need to figure out how to interact with a search engine in python. We recommend using the following python library which connects to google. https://breakingcode.wordpress.com/2010/06/29/google-search-python/   

If you use this library you may need to change line 85 in google.py to spoof the user-agent:
`request.add_header('User-Agent',
                      'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_3) AppleWebKit/537.75.14 (KHTML, like Gecko) Version/7.0.3 Safari/7046A194A')`

You will most likely run into many other HTTP errors so be ready to break out some exception handling. 

### Putting It All Together

Using the file `Crawler.py` create a class that implements the following algorithm:

```
Setup the cache structure
For each list of items
    For each item in the list
        Use search engine to find the N=10 most relevant URL's
        For each URL
            Download, Parse & cache each website # if not already in the cache
            Update information in the cache database
```