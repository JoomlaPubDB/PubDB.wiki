**Summary:**

Class PubdbBibTexExporter
class to export literature in BibTeX formatting for download

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public __construct()](./#method___construct)
* [public startExport()](./#method_startExport)
* [private getItems()](./#method_getItems)
* [private formatItems()](./#method_formatItems)
* [private buildBibTexOutput()](./#method_buildBibTexOutput)
* [private getCiteKey()](./#method_getCiteKey)
* [private formatAuthors()](./#method_formatAuthors)
* [private formatBibTexString()](./#method_formatBibTexString)
---
### Details
* File: [PubdbBibTexExporter.php](../files/PubdbBibTexExporter.md)
* Package: Default
* Class Hierarchy:
  * \PubDB\PubdbBibTexExporter
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

---
## Methods
<a name="method___construct" class="anchor"></a>
#### public __construct() 

```
public __construct(  $ids) 
```

**Details:**
* Inherited From: [\PubDB\PubdbBibTexExporter](../classes/PubDB.PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $ids  |  |




<a name="method_startExport" class="anchor"></a>
#### public startExport() : string

```
public startExport() : string
```

**Summary**

Public entry point to trigger export, call database function to get all items
and build export

**Details:**
* Inherited From: [\PubDB\PubdbBibTexExporter](../classes/PubDB.PubdbBibTexExporter.md)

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
* Inherited From: [\PubDB\PubdbBibTexExporter](../classes/PubDB.PubdbBibTexExporter.md)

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
* Inherited From: [\PubDB\PubdbBibTexExporter](../classes/PubDB.PubdbBibTexExporter.md)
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
* Inherited From: [\PubDB\PubdbBibTexExporter](../classes/PubDB.PubdbBibTexExporter.md)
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
* Inherited From: [\PubDB\PubdbBibTexExporter](../classes/PubDB.PubdbBibTexExporter.md)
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
* Inherited From: [\PubDB\PubdbBibTexExporter](../classes/PubDB.PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  |  |

**Returns:** string

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_formatBibTexString" class="anchor"></a>
#### private formatBibTexString() : string&amp;#124;array&lt;mixed,string&gt;

```
private formatBibTexString(  $value) : string&amp;#124;array&lt;mixed,string&gt;
```

**Summary**

Format strings to get ensure BibTex format.

**Description**

Add Brackets, replace special chars with escaping etc

**Details:**
* Inherited From: [\PubDB\PubdbBibTexExporter](../classes/PubDB.PubdbBibTexExporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $value  |  |

**Returns:** string&#124;array&lt;mixed,string&gt;

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |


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
