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
 