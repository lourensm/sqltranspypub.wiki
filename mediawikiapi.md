# Alternative to brute force harvesting? #

## First glipse at the api ##

https://vandermeij.familyds.com/mediawiki/api.php?action=query&list=allpages

https://vandermeij.familyds.com/mediawiki/api.php?action=query&list=allpages&aplimit=300

https://en.wikipedia.org/w/api.php?action=query&titles=Albert%20Einstein&prop=extlinks

https://www.mediawiki.org/w/api.php?action=query&prop=info&titles=Main%20Page

## sitemap generator tool(s) ##

https://www.mediawiki.org/wiki/Manual:GenerateSitemap.php

Ok, this does work on my local mediawiki:

1. cd to mediawiki/maintenance
1. php generateSitemap.php

```
#!text

0 ()
	/Library/WebServer/Documents/MediaWiki/maintenance/sitemap-wikipeter-NS_0-0.xml.gz
1 (Talk)
	/Library/WebServer/Documents/MediaWiki/maintenance/sitemap-wikipeter-NS_1-0.xml.gz
2 (User)
	/Library/WebServer/Documents/MediaWiki/maintenance/sitemap-wikipeter-NS_2-0.xml.gz
4 (Wiki Peter)
	/Library/WebServer/Documents/MediaWiki/maintenance/sitemap-wikipeter-NS_4-0.xml.gz
6 (File)
	/Library/WebServer/Documents/MediaWiki/maintenance/sitemap-wikipeter-NS_6-0.xml.gz
8 (MediaWiki)
	/Library/WebServer/Documents/MediaWiki/maintenance/sitemap-wikipeter-NS_8-0.xml.gz
10 (Template)
	/Library/WebServer/Documents/MediaWiki/maintenance/sitemap-wikipeter-NS_10-0.xml.gz

```

A sitemap is generated for each namespace.

Inspecting generateSitemap.php is useful:


```
#!php

// Custom main namespaces
		$this->priorities[self::GS_MAIN] = '0.5';
		// Custom talk namesspaces
		$this->priorities[self::GS_TALK] = '0.1';
		// MediaWiki standard namespaces
		$this->priorities[NS_MAIN] = '1.0';
		$this->priorities[NS_TALK] = '0.1';
		$this->priorities[NS_USER] = '0.5';
		$this->priorities[NS_USER_TALK] = '0.1';
		$this->priorities[NS_PROJECT] = '0.5';
		$this->priorities[NS_PROJECT_TALK] = '0.1';
		$this->priorities[NS_FILE] = '0.5';
		$this->priorities[NS_FILE_TALK] = '0.1';
		$this->priorities[NS_MEDIAWIKI] = '0.0';
		$this->priorities[NS_MEDIAWIKI_TALK] = '0.1';
		$this->priorities[NS_TEMPLATE] = '0.0';
		$this->priorities[NS_TEMPLATE_TALK] = '0.1';
		$this->priorities[NS_HELP] = '0.5';
		$this->priorities[NS_HELP_TALK] = '0.1';
		$this->priorities[NS_CATEGORY] = '0.5';
		$this->priorities[NS_CATEGORY_TALK] = '0.1';
...
/**
	 * Return a database resolution of all the pages in a given namespace
	 *
	 * @param int $namespace Limit the query to this namespace
	 * @return Resource
	 */
	function getPageRes( $namespace ) {
		return $this->dbr->select( 'page',
			[
				'page_namespace',
				'page_title',
				'page_touched',
				'page_is_redirect'
			],
			[ 'page_namespace' => $namespace ],
			__METHOD__
		);
	}
```


https://www.mediawiki.org/wiki/API:Database_field_and_API_property_associations

https://vandermeij.familyds.com/mediawiki/api.php?action=query&titles=Hoofdpagina&prop=info

Get info per page ....
https://www.mediawiki.org/wiki/API:Query#Generators

https://vandermeij.familyds.com/mediawiki/api.php?action=query&generator=allpages&prop=info&format=jsonfm&formatversion=2

https://vandermeij.familyds.com/mediawiki/api.php?action=query&generator=allpages&prop=info|extlinks&format=jsonfm&formatversion=2

## Is there python access to mediawiki api? ##

https://mwclient.readthedocs.io/en/latest/

https://mwclient.readthedocs.io/en/latest/reference/site.html

## Evaluation ##

This seems very useful:

* Will do away with local caching of raw content.

* No beautifulsoup parsing needed.

## Conclusion ##

Consider splitting off the mediawiki part of the sitemap generation and make an
alternative implementation based on the mediawiki api.

The simplest solution would be to not do any programming but write a cron job that
refreshes the mediawiki specific sitemaps.