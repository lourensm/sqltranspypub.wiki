# Sitemap Generator #

The sitemap generator has been tuned to and only tested for Peters' website. 


```
#!python
usage: sitemapgenerator.py [-h] [--user {peter,lourens}] [--settings SETTINGS]
                           [--crawlcount CRAWLCOUNT] [--recrawl] [--norecrawl]
                           [--debugging] [--urlsourceprint]
                           [--mediawikinotfromcache]

sitemapgenerator

optional arguments:
  -h, --help            show this help message and exit
  --user {peter,lourens}
                        For some users settings files are predefined (default:
                        None)
  --settings SETTINGS   json settings file (default: None)
  --crawlcount CRAWLCOUNT
                        stop afer crawling crawlcount (default: None)
  --recrawl             stop after crawling crawlcount (default: False)
  --norecrawl           stop after crawling crawlcount (default: False)
  --debugging           untested debugging code (default: False)
  --urlsourceprint      add url sources to printout (default: False)
  --mediawikinotfromcache
                        mediawiki pages:don''t compare with existing cache
                        (default: False)
```

If no ``--settings SETTING`` is present, the settings file is determined by
the current user name lowercased:

```
#!text

USER     SETTINGS
lourens  settings/local_lourens.json
peter    settings/local_peter.json
```

 
Example settings file `settings/local_lourens.json`:


```
#!json

{
  "destination_file": "sitemap.xml",
  "log_file": "generated/sitemaplog.html",
  "open_log_in_browser": true,
  "console_log_file": "generated/sitemapconsole.txt",

  "cache_dir": "generated/cache",
  "base_url": "https://vandermeij.familyds.com/",
  "start_pages": [
    "index.htm",
    "mediawiki/index.php/Hoofdpagina"
  ],
  "ignore_query_prefixes": [
    "https://vandermeij.familyds.com/KKTree/familytree"
  ],
  "urlsourceprint": true,
  "skip_private_urls": true,
  "mediawikiprefix": "mediawiki/index.php",
  "mw_url_form" : "path",
  "doc_mw_url_form" : "how will mediawiki urls be encoded : path, title, leave",
  "recrawl": true
}
```
## skip_private_urls ##

Do not crawl private pages; do not add them to sitemap.xml. Private pages are detected by
looking at the ending string of the web page. In Peters' protection tool, the last line is:

```
#!html

<!--This Page is Password Protected-->
```


## mw_url_form ##

One of "path", "title" or "leave":

    How should mediawiki urls be encoded, as mediawikiprefix/title_as_path, as  mediawikiprefix?title=path
    or leave the url representation as is.

## ignore_query_prefixes ##

List of url prefixes:

      If a url starts with one of those prefixes, the query parameter is not added to sitemap.xml

## (no)recrawl ##

If `norecrawl` is true, the program looks in the cache for available content and if available simply uses that, assuming that the url content has not changed.

The recrawl value is specified in the `SETTINGS` file, but can be overruled by command line arguments
`--norecrawl` or `--recrawl`.

## Statistics ##

Statistics is returned in a file sitemaplog.html.

Special attention is payed to detecting occurrence of scheme variants in urls:

    If "base_url": "https://vandermeij.familyds.com/" the if an url is encountered 
    starting with "http://vandermeij.familyds.com/" this is marked in a section 


## Notes ##

* Parameter values are determined by combination of `SETTINGS` json file and command line arguments.
* The `<lastmod>` in `sitemap.xml` is the last time the url has been crawled with new content compared to earlier crawls. 
* Nothing is done regarding redirecting webpages. 
* Some care is taken to handle mediawiki:
     * The urls are normalized, spurious parameters are removed
     * Some urls are ignored(oldid, diff, printable, redirect)
     * The raw mediawiki code is (additionally) harvested and used to determine lastmod times.





## Issues ##

* The crawled files are analysed by means of the extension of the urls. This should have been by means of the content-type.

## Performance ##

Slow,... but profiling leads to html5parser taking 58/63 of time.

Some calls or some number of calls could be improved such as test_to_crawl, called 34000 times,
yet total takes only 1.08/63 of time.

Although ... I could try using lxml, ouch... is 14 seconds compared to 63 for html5lib.

Alas... the results seem to differ for lxml vs html5lib.