# Wikidata

Wikidata is a free and open knowledge base that can be read and edited by both humans and machines.

Wikidata acts as central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wikisource, and others.

Wikidata also provides support to many other sites and services beyond just Wikimedia projects! The content of Wikidata is available under a free license, exported using standard formats, and can be interlinked to other open data sets on the linked data web.

Wikidata is a free, collaborative, multilingual, secondary database, collecting structured data to provide support for Wikipedia, Wikimedia Commons, the other wikis of the Wikimedia movement, and to anyone in the world.

## The Wikidata repository

The Wikidata repository consists mainly of items, each one having a label, a description and any number of aliases. Items are uniquely identified by a Q followed by a number, such as Douglas Adams (Q42).

Statements describe detailed characteristics of an Item and consist of a property and a value. Properties in Wikidata have a P followed by a number, such as with educated at (P69).

For a person, you can add a property to specify where they were educated, by specifying a value for a school. For buildings, you can assign geographic coordinates properties by specifying longitude and latitude values. Properties can also link to external databases. A property that links an item to an external database, such as an authority control database used by libraries and archives, is called an identifier. Special Sitelinks connect an item to corresponding content on client wikis, such as Wikipedia, Wikibooks or Wikiquote.

All this information can be displayed in any language, even if the data originated in a different language. When accessing these values, client wikis will show the most up-to-date data.

## Wikidata Query Service

Have you ever wondered about questions like these?

* What are the largest cities in the world that have a female mayor?

* What airports are located within 100km of Berlin?

* Who were all known descendants of Genghis Khan?

Wikidata has the answers.

The query language used to ask questions like that on Wikidata is called SPARQL.

## Wikidata API

The MediaWiki API is a mature and stable interface that is actively supported and improved.

There are many actions provided by Wikidata but since we are going to use search I focused on that. 

**wbsearchentities**: Searches for entities using labels and aliases.

example: 

action: [https://www.wikidata.org/w/api.php?action=wbsearchentities&search=kasim&language=en&format=json](https://www.wikidata.org/w/api.php?action=wbsearchentities&search=kasim&language=en&format=json)

output: 

{"searchinfo":{"search":"kasim"},"search":[{"repository":"","id":"Q18593617","concepturi":"http://www.wikidata.org/entity/Q18593617","title":"Q18593617","pageid":20125976,"url":"//www.wikidata.org/wiki/Q18593617","label":"Kasim","description":"genus of crustaceans","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q37178440","concepturi":"http://www.wikidata.org/entity/Q37178440","title":"Q37178440","pageid":38556724,"url":"//www.wikidata.org/wiki/Q37178440","label":"Kasim","description":"family name","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q61557310","concepturi":"http://www.wikidata.org/entity/Q61557310","title":"Q61557310","pageid":61408035,"url":"//www.wikidata.org/wiki/Q61557310","label":"Kasim","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q21517335","concepturi":"http://www.wikidata.org/entity/Q21517335","title":"Q21517335","pageid":23561937,"url":"//www.wikidata.org/wiki/Q21517335","label":"Dilxat Kasim","description":"botanist","match":{"type":"alias","language":"en","text":"Kasim"},"aliases":["Kasim"]},{"repository":"","id":"Q25908012","concepturi":"http://www.wikidata.org/entity/Q25908012","title":"Q25908012","pageid":27861007,"url":"//www.wikidata.org/wiki/Q25908012","label":"Kasim","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q34878334","concepturi":"http://www.wikidata.org/entity/Q34878334","title":"Q34878334","pageid":36306972,"url":"//www.wikidata.org/wiki/Q34878334","label":"Kasim","description":"mountain in Nigeria","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q11929688","concepturi":"http://www.wikidata.org/entity/Q11929688","title":"Q11929688","pageid":13096898,"url":"//www.wikidata.org/wiki/Q11929688","label":"Kasim","match":{"type":"label","language":"en","text":"Kasim"}}],"search-continue":7,"success":1}