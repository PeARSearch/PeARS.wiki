This walkthrough is under construction!
***

In PeARS/pears/, you will find the indexer/ directory, which contains the code related to indexing:

* retrieve_raw_data.py
* htmlparser.py
* pdfparser.py
* runDistSemWeighted.py
* [detect_open.py](https://github.com/PeARSearch/PeARS/wiki/_new#detect_openpy)
* caching.py
* mkLocalProfile.py
* mkWordClouds.py
* hierarchClustering.py
* clean.py
* xowa.py

***

### retrieve_raw_data.py
### htmlparser.py
### pdfparser.py

***
### detect_open.py
Detect whether page is under CC license and a snippet can be extracted from it. Some sites are known to be CC: by default, PeARS knows that Wikipedia and Stackoverflow are such sites. (You can expand the list in the open_site() function.) The code also checks whether a CC image is used on the site. If the page is deemed under CC, a snippet is extracted from it for displaying in search results.

### caching.py
### mkLocalProfile.py
### mkWordClouds.py
### hierarchClustering.py
### clean.py
### xowa.py