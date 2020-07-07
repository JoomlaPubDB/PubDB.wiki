# [My Project Documentation](../home.md)

# Class: \PubdbBibTexExporter
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Class PubdbBibTexExporter
class to export literature in BibTeX formatting for download

---
### Constants
* No constants found
---
### Properties
* [private $ids](#property_ids)
* [private $umlautsMapping](#property_umlautsMapping)
* [private $defaultFields](#property_defaultFields)
* [private $articleFields](#property_articleFields)
* [private $bookFields](#property_bookFields)
* [private $bookletFields](#property_bookletFields)
* [private $inbookFields](#property_inbookFields)
* [private $incollectionFields](#property_incollectionFields)
* [private $inproceedingsFields](#property_inproceedingsFields)
* [private $manualFields](#property_manualFields)
* [private $masterthesisFields](#property_masterthesisFields)
* [private $miscFields](#property_miscFields)
* [private $phdFields](#property_phdFields)
* [private $proceedingsFields](#property_proceedingsFields)
* [private $techreportFields](#property_techreportFields)
---
### Methods
* [public __construct()](#method___construct)
* [public startExport()](#method_startExport)
* [private getItems()](#method_getItems)
* [private formatItems()](#method_formatItems)
* [private buildBibTexOutput()](#method_buildBibTexOutput)
* [private getCiteKey()](#method_getCiteKey)
* [private formatAuthors()](#method_formatAuthors)
* [private formatOthers_involved()](#method_formatOthers_involved)
* [private formatMonth()](#method_formatMonth)
* [private formatBibTexString()](#method_formatBibTexString)
---
### Details
* File: [PubdbBibTexExporter.php](../files/PubdbBibTexExporter.md)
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

<a name="property_umlautsMapping"></a>
#### private $umlautsMapping : array
---
**Type:** array
mapping table for umlauts
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="property_defaultFields"></a>
#### private $defaultFields : array
---
**Type:** array
mapping table for our database fields to  the default BibTex fields
**Details:**


<a name="property_articleFields"></a>
#### private $articleFields : array
---
**Type:** array
mapping for article ref types journal, publisher, address, subtitle
**Details:**


<a name="property_bookFields"></a>
#### private $bookFields : array
---
**Type:** array
mapping for book ref types publisher, address, subtitle
**Details:**


<a name="property_bookletFields"></a>
#### private $bookletFields : array
---
**Type:** array
mapping for booklet ref types howpublished, address, subtitle
**Details:**


<a name="property_inbookFields"></a>
#### private $inbookFields : array
---
**Type:** array
mapping for inbook ref type publisher, address, subtitle
**Details:**


<a name="property_incollectionFields"></a>
#### private $incollectionFields : array
---
**Type:** array
mapping for incollection ref type editor, publisher, address, title
**Details:**


<a name="property_inproceedingsFields"></a>
#### private $inproceedingsFields : array
---
**Type:** array
mapping for inproceedings ref type, editor, publisher, address, title, series
**Details:**


<a name="property_manualFields"></a>
#### private $manualFields : array
---
**Type:** array
mapping for manual ref type address organization
**Details:**


<a name="property_masterthesisFields"></a>
#### private $masterthesisFields : array
---
**Type:** array
mapping for masterthesis ref type school, address
**Details:**


<a name="property_miscFields"></a>
#### private $miscFields : array
---
**Type:** array
mapping for misc ref type howpublished, note
**Details:**


<a name="property_phdFields"></a>
#### private $phdFields : array
---
**Type:** array
mapping for phd ref type school, address
**Details:**


<a name="property_proceedingsFields"></a>
#### private $proceedingsFields : array
---
**Type:** array
mapping for proceedings ref type editor, publisher, address, series
**Details:**


<a name="property_techreportFields"></a>
#### private $techreportFields : array
---
**Type:** array
mapping for techreport ref type editor, institution, address, series
**Details:**



---
## Methods
<a name="method___construct" class="anchor"></a>
#### public __construct() 

```
public __construct(  $ids) 
```

**Details:**
* Inherited From: [\PubdbBibTexExporter]()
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
* Inherited From: [\PubdbBibTexExporter]()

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
* Inherited From: [\PubdbBibTexExporter]()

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
* Inherited From: [\PubdbBibTexExporter]()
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
* Inherited From: [\PubdbBibTexExporter]()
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
* Inherited From: [\PubdbBibTexExporter]()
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
* Inherited From: [\PubdbBibTexExporter]()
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
* Inherited From: [\PubdbBibTexExporter]()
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
* Inherited From: [\PubdbBibTexExporter]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  | stdClass Item Object to Fromat |

**Returns:** String - month String in BibTex format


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
* Inherited From: [\PubdbBibTexExporter]()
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