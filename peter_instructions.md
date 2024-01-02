# In short #

If the source code has changed, do the git bash step:

* git bash:

    \> cd sqltranspy

    \> git pull

CHANGED: currently the working version is in the py3 branch

  * Check that you are on the py3 branch, which you normally only have to do once. The result is remembered:

    \> git branch
    
    This will show a list of branches with an * preceding the active branch.
    If there is no py3 entry in the list or it is not active, ONLY THEN do \> git checkout py3



* open anaconda window:

    \> cd sqltranspy

    If you are on Anaconda2 and have different pythons, do

      \> conda activate py3

    \> python kkhtmlgui.py --inifile local_peter.ini

       click on htmlall

    \> python kkhtmlgui.py --inifile local_peter_private.ini


       click on htmlall

    \> python sitemapgenerator.py (will harvest all html pages)
     

# Sitemapgenerator

base_url determines what urls are considered to be in the range of the sitemap.
start_pages are the pages that together determine everything that gets mapped.




Possibly have a look at the content of the file settings/local_peter.json:

```
#!json

{
  "destination_file" : "G:/UsersDesktop/Peter/Documents/Web pages/Genealogy/sqltranspy/generated/sitemap.xml",
  "log_file": "G:/UsersDesktop/Peter/Documents/Web pages/Genealogy/sqltranspy/generated/sitemaplog.html",
  "open_log_in_browser": true,
  "console_log_file": "G:/UsersDesktop/Peter/Documents/Web pages/Genealogy/sqltranspy/generated/sitemapconsole.txt",

  "cache_dir" : "G:\\UsersDesktop\\Peter\\Documents\\Web pages\\Genealogy\\sqltranspy\\generated\\sitemap\\cache",
  "base_url" : "https://vandermeij.familyds.com/",
  "start_pages" : ["index.htm", "mediawiki/index.php/Hoofdpagina"],
  "ignore_query_prefixes": [
    "https://vandermeij.familyds.com/KKTree/familytree"
  ],
  "urlsourceprint": true,
  "mediawikiprefix": "mediawiki/index.php",
  "recrawl" : true,
  "skip_private_urls": true,
  "doc1" : "Change recrawl to true if you wish to look at all htm pages for changes",
  "doc2": "cache_dir will contain a version of all harvested html files, plus empty files corresponding to pdf, jpg, png etc files"
}
```
## Limitations of sitemapgenerator.py ##

Non html files once encountered are considered to remain the same, i.e. their
modified time is the first time the file is encountered.


# Changes #

The html generation no longer goes to W:/KKTree but to 
html results go to G:/UsersDesktop/Peter/Documents/Web pages/Genealogy/sqltranspy/generated/html

The intermediate data goes to G:/UsersDesktop/Peter/Documents/Web pages/Genealogy/sqltranspy/generated/data

The configuration files local_peter.ini and local_peter_private.ini are now downloaded by
git pull.

The "Change Ini" button and functionality has been removed. (Adapting the tk-gui
to the changed values/choices was too much of a hassle)

# Instructions for running kkhtmlgui for Peter #

1. Make sure you have the latest version of the software:

    Open the git bash window

    \> cd sqltranspy

    \> git pull

2. Open the anaconda window...

    cd sqltranspy

There are two settings files:

* settings/local_peter.ini

    contains parameters for the public html page generation

* settings/local_peter_private.ini

    contains parameters for the private html page generation

## Public html generation##

   in anaconda window:
    
    > cd sqltranspy
    > python kkhtmlgui.py --inifile local_peter.ini

   Then, in new window, click on *htmlall*
   
   The public settings:
   
    Intermediate results go to G:/UsersDesktop/Peter/Documents/Web pages/Genealogy/sqltranspy/generated/data
    html results go to G:/UsersDesktop/Peter/Documents/Web pages/Genealogy/sqltranspy/generated/html
    All html trees are filtered:
        Only accept persons occurring in http://vandermeij.familyds.com/Genealogy/FAMILY
        meij and westmaas additionally filter layers: Related and not do not publish





## Private html generation ##

   in anaconda window:
    
    > cd sqltranspy
    > python kkhtmlgui.py --inifile local_peter_private.ini

   Then, in new window, click on *htmlall*

   The private settings:

   Intermediate results go to G:/UsersDesktop/Peter/Documents/Web pages/Genealogy/sqltranspy/generated/data
   html results go to G:/UsersDesktop/Peter/Documents/Web pages/Genealogy/sqltranspy/generated/private/html
   Only meij and westmaas are filtered: only layer Related.