PeARS allows you to index pages from your Firefox history, or directly from a file containing URLs (one per line).

We'll assume you're in your PeARS/ directory. From there, run _indexer.py_. If indexing from history, give the number of pages you want to index (remember, it will take a while if you want to index a lot: PeARS has to fetch them from the Web). The following will index the 50 most recent pages from your history.

`python indexer.py --history 50`

If you have a file with urls ready to index (let's call it _urls.txt_), then do the following:

`python indexer.py --file urls.txt`

You can cache the pages you're indexing by adding the --cache flag to your command. So for instance:

`python indexer.py --file urls.txt --cache`

When caching, files are saved in your html_cache folder. Note that at this point in time, only text is cached.