## This page is outdated

PeARS uses a computational linguistics technique called distributional semantics (DS) -- there is a lightweight intro to the topic here: [http://aurelieherbelot.net/research/distributional-semantics-intro/](http://aurelieherbelot.net/research/distributional-semantics-intro/). DS analyses large bodies of text to learn conceptual representations in terms of points in a vector space. In the case of PeARS, we have a 400-dimension vector space, so basically each concept (e.g. 'cat', 'dog', 'red', 'contribute') is represented by 400 numbers which express its 'meaning'. The vectors PeARS knows about are in the _open_vectors.db_ database.



# Querying

PeARS comes with three demo users installed locally in the demo/ directory. So when you first try searching, the system will go through those demo pears.

The code necessary for querying is included in the app/ folder.

_views.py_ is responsible for displaying the search page at localhost:5000. We have a two-step process for search. Step 1 decides which pears on the network might be useful to answer the query (so that we don't have to query thousands of nodes). Step 2 retrieves some relevant files from the pears identified in Step 1 to get out URLs of actual web pages which might answer the query:

Step 1: the query is converted into a DS representation by (roughly speaking) adding up the vectors of the words it contains: this is performed by the _mkQueryDist()_ function in _utils.py_. If I search for 'python programming', it adds up the vectors for 'python' and 'programming' (adding some entropy), ending up with 400 numbers that represent that query. This representation is compared with the signatures of all pears in the _shared_pears_ids.txt_ file, using the cosine similarity measure: this step is performed by _findBestPears.py_. The 'best' pears are recorded.

Step 2: The best pears are then accessed, i.e. their _doc.dists.txt_ files are retrieved, and the query is again compared to the DS representations of each document on the pear (by _web/scorePages.py_). The best documents are then displayed on the results page, together with their word clouds (as read from the file _wordsclouds.txt_). On the right-hand side of the results page, there is a box supposed to contain the 'profile picture' of each pear, which we can hover over to get a little greetings message. The idea is that people might want to personalise their pear – this is not very important for the moment.

# Indexing
It is possible to index pages by feeding a list of urls to _indexPages.py_. The script retrieves pages using the lynx browser and performs the following operations on the files:

1. part-of-speech tagging using the _textblob_aptagger_ module ([written by Matthew Honnibal](https://honnibal.wordpress.com/2013/09/11/a-good-part-of-speechpos-tagger-in-about-200-lines-of-python/)): this gives each word a 'part-of-speech' (POS), i.e. finds out whether the word is a noun, an adjective, a verb, etc (this is run by _local/runTextBlobTagger.py_);
2. get a DS representation for the document by adding up the vectors for each word occurring on the page -- so the 'meaning' of a document ends up being a list of 300 numbers, as for the single words (_local/runDistSem.py_);
3. make a positional index for the document (I explain briefly what a positional index is in the course of this blog entry: [http://aurelieherbelot.net/copyright-vs-privacy/](http://aurelieherbelot.net/copyright-vs-privacy/)). It basically tells you which words appear where on the page (_local/mkPositionalIndex.py_);
4. update the 'signature' of the pear (I use 'pear' to refer to peers in the network :-) ) by summing the DS representations of all new documents and adding them to the existing signature (which is again a list of 300 numbers, contained in the _profile.txt_ file of each pear)
5. make a word cloud of the most important words in each document, to be displayed in search results (we are not doing snippets at the moment: see why in the blog entry mentioned before ([http://aurelieherbelot.net/copyright-vs-privacy/](http://aurelieherbelot.net/copyright-vs-privacy/)): _local/mkWordClouds.py_.

Four of the files produced have to be shared on some website to constitute a pear:
* _doc.dists.txt_  = the DS representations of the documents indexed by that pear
* _profile.txt_ = the pear's profile
* _urls.dict.txt_ = a dictionary mapping file identifiers to urls
* _wordclouds.txt_ = the produced wordclouds for each indexed document

You can look at these files in e.g. _web/demo1pear/_.

At query time, we will need to know which pears are on the network, but also their signatures. This is contained in the file _shared_pears_ids.txt_. This file has to be shared by all pears on the network, and updated regularly.
