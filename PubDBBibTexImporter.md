### Summary
---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public __construct()](#method___construct)
* [public startImport()](#method_startImport)
* [private importLiterature()](#method_importLiterature)
* [private insertLiterature()](#method_insertLiterature)
* [private checkRelationAuthor()](#method_checkRelationAuthor)
* [private getAuthorIdFromDB()](#method_getAuthorIdFromDB)
* [private checkRelationType()](#method_checkRelationType)
* [private checkRelationPublisher()](#method_checkRelationPublisher)
* [private checkRelationJournal()](#method_checkRelationJournal)
* [private checkRelationSeries()](#method_checkRelationSeries)
* [private formatAuthor()](#method_formatAuthor)
* [private removeBracketsFromString()](#method_removeBracketsFromString)
* [private cleanUpString()](#method_cleanUpString)
---
### Details
* File: [PubdbBibTexImporter.php](../files/PubdbBibTexImporter.md)
* Package: Default
* Class Hierarchy:
  * \PubDB\PubdbBibTexImporter

---
## Methods
<a name="method___construct" class="anchor"></a>
#### public __construct() 

```
public __construct(  $file_string) 
```

**Summary**

PubdbBibTexImporter constructor.

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $file_string  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \RenanBr\BibTexParser\Exception\ParserException |  |



##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_startImport" class="anchor"></a>
#### public startImport() : array

```
public startImport() : array
```

**Summary**

Start the import process by calling the BibTex parser
After parsing go through the elements list and remove unnecessary fields and format fields.

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()

**Returns:** array

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_importLiterature" class="anchor"></a>
#### private importLiterature() : array

```
private importLiterature(  $literature_list) : array
```

**Summary**

Go though the literature list and format each.

**Description**

After chechking all relations call database insert function to insert the literature to the database.
return an array of IDs of the imported literatures

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $literature_list  |  |

**Returns:** array

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_insertLiterature" class="anchor"></a>
#### private insertLiterature() : mixed

```
private insertLiterature(  $literature) : mixed
```

**Summary**

Insert the given literature to the database after reformatting all fields.

**Description**

return the id of the literature

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $literature  |  |

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkRelationAuthor" class="anchor"></a>
#### private checkRelationAuthor() : mixed&amp;#124;string

```
private checkRelationAuthor(  $params) : mixed&amp;#124;string
```

**Summary**

Check if authors already exist and return the the id.

**Description**

If not create new one and return the id of the new inserted author.
Return multiple Ids as comma separated list when there are more then one author

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** mixed&#124;string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_getAuthorIdFromDB" class="anchor"></a>
#### private getAuthorIdFromDB() : mixed

```
private getAuthorIdFromDB(  $first_name,   $last_name) : mixed
```

**Summary**

Query database to get author ids by first and last name
create new one if none is found

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $first_name  |  |
| <code></code> | $last_name  |  |

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_checkRelationType" class="anchor"></a>
#### private checkRelationType() : mixed&amp;#124;string

```
private checkRelationType(  $params) : mixed&amp;#124;string
```

**Summary**

Check if literature typ exists and return id or misc id as fallback

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** mixed&#124;string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_checkRelationPublisher" class="anchor"></a>
#### private checkRelationPublisher() : mixed&amp;#124;string

```
private checkRelationPublisher(  $params) : mixed&amp;#124;string
```

**Summary**

Check if publisher already exists and return id of the exists or create new one and return the new id

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** mixed&#124;string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_checkRelationJournal" class="anchor"></a>
#### private checkRelationJournal() : mixed&amp;#124;string

```
private checkRelationJournal(  $params) : mixed&amp;#124;string
```

**Summary**

Check if journal already exists and return id of the exists or create new one and return the new id

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** mixed&#124;string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_checkRelationSeries" class="anchor"></a>
#### private checkRelationSeries() : mixed&amp;#124;string

```
private checkRelationSeries(  $params) : mixed&amp;#124;string
```

**Summary**

Check if series title already exists and return id of the exists or create new one and return the new id

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** mixed&#124;string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_formatAuthor" class="anchor"></a>
#### private formatAuthor() : string

```
private formatAuthor(  $authors) : string
```

**Summary**

Reformat BibTex Author String, explode Author String by "and".

**Description**

Reformat Author names end remove escaping from BibTex format.

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $authors  |  |

**Returns:** string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_removeBracketsFromString" class="anchor"></a>
#### private removeBracketsFromString() : string

```
private removeBracketsFromString(  $string) : string
```

**Summary**

remove BibTex standard formatting Brackets from String

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $string  | String with brackets |

**Returns:** string - formatted String

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_cleanUpString" class="anchor"></a>
#### private cleanUpString() : string

```
private cleanUpString(  $string) : string
```

**Summary**

clean up whitespaces and replace umlauts

**Details:**
* Inherited From: [\PubDB\PubdbBibTexImporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $string  | String to format |

**Returns:** string - formatted String

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |


---

### Top Namespaces

* [\PubDB](../namespaces/PubDB.html.md)

---

### Reports
* [Errors - 18](../reports/errors.md)
* [Markers - 0](../reports/markers.md)
* [Deprecated - 0](../reports/deprecated.md)

---

This document was automatically generated from source code comments on 2020-07-05 using [phpDocumentor](http://www.phpdoc.org/) and [fr3nch13/phpdoc-markdown](https://github.com/fr3nch13/phpdoc-markdown)
