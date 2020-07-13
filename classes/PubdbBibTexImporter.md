# [PubDB](../home.md)

# Class: \PubdbBibTexImporter
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Class PubdbBibTexImporter
Class to import BibTex files to the database. For the parsing process of the BibTex format a external library is used.

**Description:**

The parsed data will be checked with the data in the database and new entries will be imported.

---
### Constants
* No constants found
---
### Properties
* [private $parser](../classes/PubdbBibTexImporter.md#property_parser)
* [private $listener](../classes/PubdbBibTexImporter.md#property_listener)
* [private $latexMapping](../classes/PubdbBibTexImporter.md#property_latexMapping)
* [private $fieldMapping](../classes/PubdbBibTexImporter.md#property_fieldMapping)
* [private $json_file](../classes/PubdbBibTexImporter.md#property_json_file)
---
### Methods
* [public __construct()](../classes/PubdbBibTexImporter.md#method___construct)
* [public startImport()](../classes/PubdbBibTexImporter.md#method_startImport)
* [private importLiterature()](../classes/PubdbBibTexImporter.md#method_importLiterature)
* [private insertLiterature()](../classes/PubdbBibTexImporter.md#method_insertLiterature)
* [private checkRelationAuthor()](../classes/PubdbBibTexImporter.md#method_checkRelationAuthor)
* [private checkRelationEditor()](../classes/PubdbBibTexImporter.md#method_checkRelationEditor)
* [private getPersonIDFromDB()](../classes/PubdbBibTexImporter.md#method_getPersonIDFromDB)
* [private checkRelationType()](../classes/PubdbBibTexImporter.md#method_checkRelationType)
* [private checkRelationPublisher()](../classes/PubdbBibTexImporter.md#method_checkRelationPublisher)
* [private getPublisherIDFromDB()](../classes/PubdbBibTexImporter.md#method_getPublisherIDFromDB)
* [private checkRelationJournal()](../classes/PubdbBibTexImporter.md#method_checkRelationJournal)
* [private checkRelationSeries()](../classes/PubdbBibTexImporter.md#method_checkRelationSeries)
* [private checkRelationKeywords()](../classes/PubdbBibTexImporter.md#method_checkRelationKeywords)
* [private formatAuthor()](../classes/PubdbBibTexImporter.md#method_formatAuthor)
* [private updateState()](../classes/PubdbBibTexImporter.md#method_updateState)
* [private formatMonth()](../classes/PubdbBibTexImporter.md#method_formatMonth)
* [private formatIsbn()](../classes/PubdbBibTexImporter.md#method_formatIsbn)
* [private removeBracketsFromString()](../classes/PubdbBibTexImporter.md#method_removeBracketsFromString)
* [private cleanUpString()](../classes/PubdbBibTexImporter.md#method_cleanUpString)
---
### Details
* File: [administrator/helpers/PubdbBibTexImporter.php](../files/administrator.helpers.PubdbBibTexImporter.md)
* Package: Default
* Class Hierarchy:
  * \PubdbBibTexImporter
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |
---
## Properties
<a name="property_parser"></a>
#### private $parser : \RenanBr\BibTexParser\Parser()
---
**Type:** \RenanBr\BibTexParser\Parser()
BibTex Parser instance
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_listener"></a>
#### private $listener : \RenanBr\BibTexParser\Listener()
---
**Type:** \RenanBr\BibTexParser\Listener()
BibTex Listener instance
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_latexMapping"></a>
#### private $latexMapping : array
---
**Type:** array
mapping table for umlauts
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_fieldMapping"></a>
#### private $fieldMapping : array
---
**Type:** array
mapping table for database and BibTex format
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_json_file"></a>
#### private $json_file : String
---
**Type:** String
json file path for latex mapping
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |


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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $file_string  | String file path of the import file |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \RenanBr\BibTexParser\Exception\ParserException |  |



##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_startImport" class="anchor"></a>
#### public startImport() : array

```
public startImport() : array
```

**Summary**

Start the import process by calling the BibTex parser
After parsing go through the elements list and remove unnecessary fields and format fields.

**Details:**
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)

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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** mixed&#124;string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_checkRelationEditor" class="anchor"></a>
#### private checkRelationEditor() : mixed&amp;#124;string

```
private checkRelationEditor(  $params) : mixed&amp;#124;string
```

**Summary**

Check if person or editor already exist and return the the id.

**Description**

If not create new one and return the id of the new inserted person.
Return multiple Ids as comma separated list when there are more then one author

**Details:**
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** mixed&#124;string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_getPersonIDFromDB" class="anchor"></a>
#### private getPersonIDFromDB() : mixed

```
private getPersonIDFromDB(  $first_name,   $last_name) : mixed
```

**Summary**

Query database to get author ids by first and last name
create new one if none is found

**Details:**
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** mixed&#124;string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_getPublisherIDFromDB" class="anchor"></a>
#### private getPublisherIDFromDB() : integer

```
private getPublisherIDFromDB(  $name) : integer
```

**Summary**

Check database for existing publisher or insert new one by name.

**Description**

In both cases return the id of the publisher.

**Details:**
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $name  | publisher name |

**Returns:** integer - publisher id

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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** mixed&#124;string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_checkRelationKeywords" class="anchor"></a>
#### private checkRelationKeywords() : mixed&amp;#124;string

```
private checkRelationKeywords(  $item) : mixed&amp;#124;string
```

**Summary**

Check if the keywords of the literature already exist.

**Description**

If not insert a new keyword into the database and return a list of IDs.

**Details:**
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  |  |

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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $authors  |  |

**Returns:** string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_updateState" class="anchor"></a>
#### private updateState() : mixed

```
private updateState(  $table,   $id) : mixed
```

**Summary**

Update the State of an Element to 1 so it's published.

**Description**

Joomla! won't delete elements instead, they are changing states with this the unpublished state will be updated
and the element ist active again

**Details:**
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $table  | String table name of the element |
| <code></code> | $id  | int id of the element |

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_formatMonth" class="anchor"></a>
#### private formatMonth() : String

```
private formatMonth(  $month) : String
```

**Summary**

Format BibTex month String to numeric value jan => 1

**Details:**
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $month  | String month to format |

**Returns:** String - formatted month string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_formatIsbn" class="anchor"></a>
#### private formatIsbn() : string&amp;#124;array&lt;mixed,string&gt;

```
private formatIsbn(  $isbn) : string&amp;#124;array&lt;mixed,string&gt;
```

**Summary**

Remove "-" from isbn to fit database format

**Details:**
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $isbn  | isbn number to format |

**Returns:** string&#124;array&lt;mixed,string&gt; - formatted string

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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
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
* Inherited From: [\PubdbBibTexImporter](../classes/PubdbBibTexImporter.md)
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

* [\Composer](../namespaces/Composer.html.md)
* [\RenanBr](../namespaces/RenanBr.html.md)

---

### Reports
* [Errors - 504](../reports/errors.md)
* [Markers - 0](../reports/markers.md)
* [Deprecated - 0](../reports/deprecated.md)

---

This document was automatically generated from source code comments on 2020-07-13 using [phpDocumentor](http://www.phpdoc.org/) and [fr3nch13/phpdoc-markdown](https://github.com/fr3nch13/phpdoc-markdown)
