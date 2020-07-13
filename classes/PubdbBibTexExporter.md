# [PubDB](../home.md)

# Class: \PubdbBibTexExporter
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Class PubdbBibTexExporter
Class to export literature in BibTeX formatting for download.

**Description:**

Use the publication_list database View as base for all the data. Export every entry in the table or only
the literature with the given id.

---
### Constants
* No constants found
---
### Properties
* [private $ids](../classes/PubdbBibTexExporter.md#property_ids)
* [private $latexMapping](../classes/PubdbBibTexExporter.md#property_latexMapping)
* [private $json_file](../classes/PubdbBibTexExporter.md#property_json_file)
* [private $defaultFields](../classes/PubdbBibTexExporter.md#property_defaultFields)
* [private $articleFields](../classes/PubdbBibTexExporter.md#property_articleFields)
* [private $bookFields](../classes/PubdbBibTexExporter.md#property_bookFields)
* [private $bookletFields](../classes/PubdbBibTexExporter.md#property_bookletFields)
* [private $inbookFields](../classes/PubdbBibTexExporter.md#property_inbookFields)
* [private $incollectionFields](../classes/PubdbBibTexExporter.md#property_incollectionFields)
* [private $inproceedingsFields](../classes/PubdbBibTexExporter.md#property_inproceedingsFields)
* [private $manualFields](../classes/PubdbBibTexExporter.md#property_manualFields)
* [private $masterthesisFields](../classes/PubdbBibTexExporter.md#property_masterthesisFields)
* [private $miscFields](../classes/PubdbBibTexExporter.md#property_miscFields)
* [private $phdFields](../classes/PubdbBibTexExporter.md#property_phdFields)
* [private $proceedingsFields](../classes/PubdbBibTexExporter.md#property_proceedingsFields)
* [private $techreportFields](../classes/PubdbBibTexExporter.md#property_techreportFields)
---
### Methods
* [public __construct()](../classes/PubdbBibTexExporter.md#method___construct)
* [public startExport()](../classes/PubdbBibTexExporter.md#method_startExport)
* [private getItems()](../classes/PubdbBibTexExporter.md#method_getItems)
* [private formatItems()](../classes/PubdbBibTexExporter.md#method_formatItems)
* [private buildBibTexOutput()](../classes/PubdbBibTexExporter.md#method_buildBibTexOutput)
* [private getCiteKey()](../classes/PubdbBibTexExporter.md#method_getCiteKey)
* [private formatAuthors()](../classes/PubdbBibTexExporter.md#method_formatAuthors)
* [private formatOthers_involved()](../classes/PubdbBibTexExporter.md#method_formatOthers_involved)
* [private formatMonth()](../classes/PubdbBibTexExporter.md#method_formatMonth)
* [private formatKeywords()](../classes/PubdbBibTexExporter.md#method_formatKeywords)
* [private formatBibTexString()](../classes/PubdbBibTexExporter.md#method_formatBibTexString)
---
### Details
* File: [administrator/helpers/PubdbBibTexExporter.php](../files/administrator.helpers.PubdbBibTexExporter.md)
* Package: Com_Pubdb
* Class Hierarchy:
  * \PubdbBibTexExporter
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |
---
## Properties
<a name="property_ids"></a>
#### private $ids : array
---
**Type:** array
array with literature ids to export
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

<a name="property_defaultFields"></a>
#### private $defaultFields : mixed
---
**Type:** mixed
Array to map database fields to BibTex fields
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_articleFields"></a>
#### private $articleFields : array
---
**Type:** array
mapping for article ref types journal, publisher, address, subtitle
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_bookFields"></a>
#### private $bookFields : array
---
**Type:** array
mapping for book ref types publisher, address, subtitle
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_bookletFields"></a>
#### private $bookletFields : array
---
**Type:** array
mapping for booklet ref types howpublished, address, subtitle
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_inbookFields"></a>
#### private $inbookFields : array
---
**Type:** array
mapping for inbook ref type publisher, address, subtitle
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_incollectionFields"></a>
#### private $incollectionFields : array
---
**Type:** array
mapping for incollection ref type editor, publisher, address, title
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_inproceedingsFields"></a>
#### private $inproceedingsFields : array
---
**Type:** array
mapping for inproceedings ref type, editor, publisher, address, title, series
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_manualFields"></a>
#### private $manualFields : array
---
**Type:** array
mapping for manual ref type address organization
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_masterthesisFields"></a>
#### private $masterthesisFields : array
---
**Type:** array
mapping for masterthesis ref type school, address
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_miscFields"></a>
#### private $miscFields : array
---
**Type:** array
mapping for misc ref type howpublished, note
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_phdFields"></a>
#### private $phdFields : array
---
**Type:** array
mapping for phd ref type school, address
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_proceedingsFields"></a>
#### private $proceedingsFields : array
---
**Type:** array
mapping for proceedings ref type editor, publisher, address, series
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_techreportFields"></a>
#### private $techreportFields : array
---
**Type:** array
mapping for techreport ref type editor, institution, address, series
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
public __construct(  $ids) 
```

**Summary**

PubdbBibTexExporter constructor.

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $ids  | mixed Ids to export |



##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_startExport" class="anchor"></a>
#### public startExport() : string

```
public startExport() : string
```

**Summary**

Public entry point to trigger export, call database function to get all items
and build export

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)

**Returns:** string - formatted BibTeX String

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_getItems" class="anchor"></a>
#### private getItems() : mixed

```
private getItems() : mixed
```

**Summary**

Query database to get all records of stored literature and if id filter exists use only these

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_formatItems" class="anchor"></a>
#### private formatItems() : array

```
private formatItems(  $items) : array
```

**Summary**

Loop through all Items and map all values to corresponding bibtex fields
If an extra formatting function exists use it in addition

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $items  | Array with all Items |

**Returns:** array - Array with formatted Items

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_buildBibTexOutput" class="anchor"></a>
#### private buildBibTexOutput() : string

```
private buildBibTexOutput(  $items) : string
```

**Summary**

Build BibTeX Literature Blocks from given items and generate random citekey for identification
and remove empty fields

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $items  | Array with all items |

**Returns:** string - formatted BibTex String

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_getCiteKey" class="anchor"></a>
#### private getCiteKey() : string

```
private getCiteKey(  $item) : string
```

**Summary**

generate unique citekey for corresponding literature with it's author, year and random number

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  | literature item |

**Returns:** string - citekey

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_formatAuthors" class="anchor"></a>
#### private formatAuthors() : string

```
private formatAuthors(  $item) : string
```

**Summary**

Format Authors of an Literature with last and first name
In addition connect them with an "and" to get BibTeX format

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  |  |

**Returns:** string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_formatOthers_involved" class="anchor"></a>
#### private formatOthers_involved() : string

```
private formatOthers_involved(  $item) : string
```

**Summary**

Format Authors of an Literature with last and first name
In addition connect them with an "and" to get BibTeX format

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  |  |

**Returns:** string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_formatMonth" class="anchor"></a>
#### private formatMonth() : String

```
private formatMonth(  $item) : String
```

**Summary**

Replace numeric month value with BibTex String

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  | stdClass Item Object to Fromat |

**Returns:** String - month String in BibTex format

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_formatKeywords" class="anchor"></a>
#### private formatKeywords() : String

```
private formatKeywords(  $item) : String
```

**Summary**

Format the in joomla! saved comma separated list of keywords to an semicolon separated list

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  | mixed Item to format |

**Returns:** String - keyword string with semicolon

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_formatBibTexString" class="anchor"></a>
#### private formatBibTexString() : string&amp;#124;array&lt;mixed,string&gt;

```
private formatBibTexString(  $value, boolean  $dq = false) : string&amp;#124;array&lt;mixed,string&gt;
```

**Summary**

Format strings to get ensure BibTex format.

**Description**

Add Brackets, replace special chars with escaping etc

**Details:**
* Inherited From: [\PubdbBibTexExporter](../classes/PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $value  |  |
| <code>boolean</code> | $dq  | flag if double quotes should be ignored |

**Returns:** string&#124;array&lt;mixed,string&gt;

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |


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
