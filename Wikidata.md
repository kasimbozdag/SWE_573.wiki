
## Wikidata API

The MediaWiki API is a mature and stable interface that is actively supported and improved.

There are many actions provided by Wikidata but since we are going to use search I focused on that. 

**wbsearchentities**: Searches for entities using labels and aliases.

example: 

action: [https://www.wikidata.org/w/api.php?action=wbsearchentities&search=kasim&language=en&format=json](https://www.wikidata.org/w/api.php?action=wbsearchentities&search=kasim&language=en&format=json)

output: 

{"searchinfo":{"search":"kasim"},"search":[{"repository":"","id":"Q18593617","concepturi":"http://www.wikidata.org/entity/Q18593617","title":"Q18593617","pageid":20125976,"url":"//www.wikidata.org/wiki/Q18593617","label":"Kasim","description":"genus of crustaceans","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q37178440","concepturi":"http://www.wikidata.org/entity/Q37178440","title":"Q37178440","pageid":38556724,"url":"//www.wikidata.org/wiki/Q37178440","label":"Kasim","description":"family name","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q61557310","concepturi":"http://www.wikidata.org/entity/Q61557310","title":"Q61557310","pageid":61408035,"url":"//www.wikidata.org/wiki/Q61557310","label":"Kasim","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q21517335","concepturi":"http://www.wikidata.org/entity/Q21517335","title":"Q21517335","pageid":23561937,"url":"//www.wikidata.org/wiki/Q21517335","label":"Dilxat Kasim","description":"botanist","match":{"type":"alias","language":"en","text":"Kasim"},"aliases":["Kasim"]},{"repository":"","id":"Q25908012","concepturi":"http://www.wikidata.org/entity/Q25908012","title":"Q25908012","pageid":27861007,"url":"//www.wikidata.org/wiki/Q25908012","label":"Kasim","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q34878334","concepturi":"http://www.wikidata.org/entity/Q34878334","title":"Q34878334","pageid":36306972,"url":"//www.wikidata.org/wiki/Q34878334","label":"Kasim","description":"mountain in Nigeria","match":{"type":"label","language":"en","text":"Kasim"}},{"repository":"","id":"Q11929688","concepturi":"http://www.wikidata.org/entity/Q11929688","title":"Q11929688","pageid":13096898,"url":"//www.wikidata.org/wiki/Q11929688","label":"Kasim","match":{"type":"label","language":"en","text":"Kasim"}}],"search-continue":7,"success":1}