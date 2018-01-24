The starter code for this part is located in `part_3/`

## Introduction

The goal of this part is to perform Boolean retrieval on the document collection you build in part 2. You will be building support for single token quires, phrase queries and quires involving the AND, OR and NEAR operators. You should create a simple text-based user interface that can be used to show off this query functionality. Finally you can compute some summary statistics to compare against the ones we provide to ensure your algorithms are correct.

## Details

To Support Boolean queries you will need to first build an inverted index out of all of the pages stored in the SearchTo-CacheURL table. Then, you will use Boolean query techniques to support five types of queries:

* Single token queries: _alternative_
* Queries using AND: _classic AND rock_
* Queries using OR: _jazz OR fusion_
* Phrasal queries (2-token): _distorted guitar_
* Queries using near: _funk NEAR soul_

#### Inverted Index

Building an inverted positional index will be essential for efficient querying. The index will have the following structure:

`Dictionary key=token` -> `Dictionary key=document id` -> `list of indicies where the token appears in the document`

Another way to think about the structure is that it is a dictionary of dictionaries of lists. 

Some Examples:

* Lets say I want to see which documents have the word `party` in them. With the inverted index I can do the following `index['party'].keys()` which will return a list of document id's.

* Lets say I want to see how many times a token appears in a document. I can do the following with the inverted index `len(index[token][doc_id])` which will return the number of times the token appears in a given document. 

Using this inverted index you will be able to support all of the described queries. 

## User Interface

You should create a text-based interface that allows users to enter queries and retrieve results.

The user-interface should have the following interactive design:

1. **Phrase Type**: Allow the users to select a token, AND, OR, Phrase and NEAR query.
2. **Phrase**: Based on the query type, the program should prompt the user for an actual query.  
3. **Results**: The system should return a list of matching search results. Each search result should list the page title, url, item type (e.g., "movie"), and item name (e.g., "Avatar"). If there are no matches, the program should indicate the no results were found.
4. The program should run until the user indicates that they wish to quit. 

## Validation

We will provide you with the results for the following quires using our system so you can compare the results from your system. 

* revolutionary
* electric
* electric AND piano
* electric OR piano
* "acoustic piano"
* "london england"
* london NEAR paris (within 5 tokens)