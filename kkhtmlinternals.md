# KKhtml internals

The python project analyses and transforms Kith and Kin pro store results. The transforms include:

* sqlite readable sql translations of the k&k pro DBISAM dat sources

* svg representation of the family tree with links to a k&k generated html output

* html representation of the family tree with links to a k&k generated html output

The project can be said to be needlessly complex as I decided to include a Makefile like dependency conversion
only changing files that need updating.

The constants that are needed to determine what the data sources are, what needs to be done with them, where (intermediate) results need to be stored, where intermediate tools are available are stored in ini files.
The ini structure is also needlessly complex with a syntax for rules with variables.
These ini files can include others.

Part of config.ini:
```ini
; Left hand side of "=" is case insensitive!
; Right hand side is case sensitive.

[sql.sqlite]
dbdirectory=%enc%DESTDIRSOURCE

[sql.mysql]
host=localhost
user=kkuser
passwd=neopiezie7
timestampfile.%source%=%enc%DESTDIRSOURCE,dirsep,txt|mysqltimestamp.txt|

[kkpro]
;sourcename values, lhs case will be ignored.
; but kkpro:SOURCES   and  kkpro:SOURCE.WORKING rhs are case sensitive (source directories)

KKPUBLICHTMLBASE=https://XXX
KKPUBLICHTML.%source%=%enc%KKPUBLICHTMLBASE,SOURCENAMEHTML
KKDATABASEROOT=/Users/XXX/KKPro3Data
kkdbsourcedir.%source%=%enc%KKDATABASEROOT,dirsep,SOURCENAME

;Renamed kktranssourcedir to kktransdbdir
kktransdbdir.%source%=%enc%DESTDIRSOURCE,txt|/trans|

;             SOURCE.HTML.SOURCE: determines SOURCENAMEHTML
SOURCE.HTML.X=X
SOURCE.HTML.X=X
SOURCE.HTML.Post=Post

;        SOURCES: sources raw: needed as directory name in kktranssourcedir.SOURCE,
;                              then should have correct upperlowercase
SOURCES=X Post
SOURCE.WORKING=Post



;Complex settings for simple thing
;Generated index files can open links in another browser window or over the current one
;Different configurations possible:
;have one of them preferred with simpler name, other with addition
;have only one generated
;below also allows to change the name of "index.html"
;for single source installations the names become e.g. "index_meij.html"

[atarget.defaultnotarget]
indexatargetprefix=index_target
indexnoatargetprefix=index

[atarget.defaulttarget]
indexatargetprefix=index
indexnoatargetprefix=index_no_target

[atarget.onlynotarget]
indexnoatargetprefix=index

[atarget.onlytarget]
indexatargetprefix=index

[atarget]
indextargetset=defaulttarget



[htmlcodefilter]
;For now, only a single (public) codefilter.
hascodefilter.%source%=true
;from the KKPUBLICHTML.%source% harvest accessible peoplecodes and store in codefilterdir.
;intermediate harvest results may be stored there

codefilter.allowregenerate.%source%=true
codefilterdir.%source%=%enc%DESTDIRSOURCE,txt|/codefilter|
codefilterfile.%source%=%enc%CODEFILTERDIRSOURCE,txt|/fcodes.txt|
; by implication will generate fcodes.txt for families... sloppy
;codefilter.allowregenerate.%source%=false
;codefilterdir.%source%=%enc%txt|codefilter|,dirsep,SOURCENAMEHTML
;codefilterfile.%source%=%enc%CODEFILTERDIRSOURCE,dirsep,txt|pnames.txt|

[filter]
;Later should have multiple filters..
kind.%source%=nofilter
kind.post=kklayerfilter

;not sure whether this works:
layerspec.post=('and', ('Related', ('not', ['Do not publish'])))

[kksql]
intermediatedb=kktest
;intermediatedb.%source%=%enc%txt|kktmp_|,NORMALIZESOURCENAME
DESTINATIONDB.%source%=%enc%txt|kktrans_|,NORMALIZESOURCENAME
;DESTINATIONDB.meij=kktrans_ander_meij (does work)

;     NORMALIZESOURCENAME

;     NORMALIZESOURCENAME used in various places, important for mysql: no "-" in normalized name
;     NORMALIZESOURCENAME.meij=AAP would give meij other normalized source name
;     currently only accepts specification "replace,-,_,lower"
NORMALIZESOURCENAME.%source%=replace,-,_,lower

[htmldest]
DESTDIRHTML=generated/html
htmlsourcedest.%source%=%enc%DESTDIRHTML,dirsep,NORMALIZESOURCENAME

htmlzip.%source%=%enc%txt|generated/html_|,NORMALIZESOURCENAME,txt|.zip|
htmlzipall=generated/html_all.zip

;must be prefix of(or whole) DESTDIRHTML
HTMLZIPPREFIX=generated
;RESULTPREFIX html setting specific data, will be stored in DESTDIRSOURCE/RESULTPREFIXfilename
RESULTPREFIX=public_


[config]
sql=sqlite
DESTDIR=generated/data
DESTDIR.%source%=%enc%DESTDIR,dirsep,NORMALIZESOURCENAME
;DESTDIR.akker=C:\aap
logfile.%source%=%enc%DESTDIRSOURCE,txt|/kk_logfile.txt|


```

Example snippet:
```ini
[ini]
includeini=config.ini

[htmldest]
DESTDIRHTML=generated/html/private
;must be prefix of(or whole) DESTDIRHTML: determines root of zip, preferably subdir of DESTDIRHTML
HTMLZIPPREFIX=generated
htmlzip.%source%=%enc%txt|generated/html_|,NORMALIZESOURCENAME,txt|.zip|
htmlzipall=generated/html_all.zip
RESULTPREFIX=private_
[kkpro]
KKDATABASEROOT=/Users/lourens/geneo/win/peter-feb18-2021/KKPro/KKPro3Data
kkdbsourcedir.%source%=%enc%KKDATABASEROOT,dirsep,SOURCENAME
kktransdbdir.%source%=%enc%KKDATABASEROOT,dirsep,SOURCENAME,txt|-trans|
SOURCE.WORKING=Meij
SOURCES=Meij Westmaas
;SOURCES=Meij Westmaas
SOURCE.HTML.Meij=MembersvanderMeij
SOURCE.HTML.Westmaas=MembersWestmaas
```

## Suggestions

I am not too happy with the dependency on a windows environment:
 the DBISAM dat files need to be converted and the only method I know of is to use the datview.exe program for that.

For my own development I adjust the settings inside my ini file in such a way that the k&k pro data resides inside a Mac accessible directory. And that the raw translated dat files are stored inside this same Mac accessible directory.

Then, from within my Mac environment I can fine tune the results of my tree representations using the intermediate sql files.

I seem to remember that datview.exe translation into sql files need more manipulation to make them readable by sqlite. The translation was somewhat ad hoc.
 