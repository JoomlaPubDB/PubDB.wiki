# [PubDB](../home.md)

# Class: \PubdbModelCitationstyle
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Pubdb model.

---
### Constants
* No constants found
---
### Properties
* [public $typeAlias](../classes/PubdbModelCitationstyle.md#property_typeAlias)
* [protected $text_prefix](../classes/PubdbModelCitationstyle.md#property_text_prefix)
* [protected $item](../classes/PubdbModelCitationstyle.md#property_item)
---
### Methods
* [public getTable()](../classes/PubdbModelCitationstyle.md#method_getTable)
* [public getForm()](../classes/PubdbModelCitationstyle.md#method_getForm)
* [public getItem()](../classes/PubdbModelCitationstyle.md#method_getItem)
* [public duplicate()](../classes/PubdbModelCitationstyle.md#method_duplicate)
* [protected loadFormData()](../classes/PubdbModelCitationstyle.md#method_loadFormData)
* [protected prepareTable()](../classes/PubdbModelCitationstyle.md#method_prepareTable)
---
### Details
* File: [administrator/models/citationstyle.php](../files/administrator.models.citationstyle.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\MVC\Model\AdminModel]()
  * \PubdbModelCitationstyle
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |
---
## Properties
<a name="property_typeAlias"></a>
#### public $typeAlias : string
---
**Type:** string
Alias to manage history control
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 3.2 |  |

<a name="property_text_prefix"></a>
#### protected $text_prefix : string
---
**Type:** string
The prefix to use with controller messages.
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="property_item"></a>
#### protected $item : null
---
**Type:** null
Item data
**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |


---
## Methods
<a name="method_getTable" class="anchor"></a>
#### public getTable() : \JTable

```
public getTable(string  $type = &#039;Citationstyle&#039;, string  $prefix = &#039;PubdbTable&#039;, array  $config = array()) : \JTable
```

**Summary**

Returns a reference to the a Table object, always creating it.

**Details:**
* Inherited From: [\PubdbModelCitationstyle](../classes/PubdbModelCitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $type  | The table type to instantiate |
| <code>string</code> | $prefix  | A prefix for the table class name. Optional. |
| <code>array</code> | $config  | Configuration array for model. Optional. |

**Returns:** \JTable - A database object

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_getForm" class="anchor"></a>
#### public getForm() : \JForm

```
public getForm(array  $data = array(), boolean  $loadData = true) : \JForm
```

**Summary**

Method to get the record form.

**Details:**
* Inherited From: [\PubdbModelCitationstyle](../classes/PubdbModelCitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $data  | An optional array of data for the form to interogate. |
| <code>boolean</code> | $loadData  | True if the form is to load its own data (default case), false if not. |
##### Throws:
| Type | Description |
| ---- | ----------- |
|  |  |

**Returns:** \JForm - A JForm object on success, false on failure

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_getItem" class="anchor"></a>
#### public getItem() : mixed

```
public getItem(integer  $pk = null) : mixed
```

**Summary**

Method to get a single record.

**Details:**
* Inherited From: [\PubdbModelCitationstyle](../classes/PubdbModelCitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>integer</code> | $pk  | The id of the primary key. |

**Returns:** mixed - Object on success, false on failure.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_duplicate" class="anchor"></a>
#### public duplicate() : boolean

```
public duplicate(  $pks) : boolean
```

**Summary**

Method to duplicate an Citationstyle

**Details:**
* Inherited From: [\PubdbModelCitationstyle](../classes/PubdbModelCitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $pks  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** boolean - True if successful.


<a name="method_loadFormData" class="anchor"></a>
#### protected loadFormData() : mixed

```
protected loadFormData() : mixed
```

**Summary**

Method to get the data that should be injected in the form.

**Details:**
* Inherited From: [\PubdbModelCitationstyle](../classes/PubdbModelCitationstyle.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
|  |  |

**Returns:** mixed - The data for the form.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_prepareTable" class="anchor"></a>
#### protected prepareTable() : void

```
protected prepareTable(\JTable  $table) : void
```

**Summary**

Prepare and sanitise the table prior to saving.

**Details:**
* Inherited From: [\PubdbModelCitationstyle](../classes/PubdbModelCitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>\JTable</code> | $table  | Table Object |

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |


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
