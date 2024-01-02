Create mediawiki imagemap from kkpro small tree
-----------------------------------------------


Regenerating the meij_klein png:

* First download new meij_klein from Peter. To /Users/lourens/geneo/win/peter-Oct7-2018/KKPro3Data/Meij_klein

* Then from parallels:

    * Run kkhtmlgui.py with local.ini...

    * Check that datview results go to KKPro3Data/Meij_klein-trans

* Back to imac

    * >$ python mwutil.py with create_html == True
 
         * generates static/family_tree_meij_klein.html

    * screen grab from >$ open static/family_tree_meij_klein.html 
      It seems that safari grab changes aspect pixels, I used firefox developer

    * move screen dump window to data/meij_klein_from_browser.png...NO

    * >$ make meij_klein..NO: did manual crop

    * edit mwutil.py: create_html=False

    * >$ python mwutil.py