# [PubDB](../home.md)

# Class: \PubdbModelImporter
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Pubdb model.

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public __construct()](../classes/PubdbModelImporter.md#method___construct)
* [public getTable()](../classes/PubdbModelImporter.md#method_getTable)
* [public getForm()](../classes/PubdbModelImporter.md#method_getForm)
* [protected loadFormData()](../classes/PubdbModelImporter.md#method_loadFormData)
---
### Details
* File: [administrator/models/importer.php](../files/administrator.models.importer.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\MVC\Model\AdminModel]()
  * \PubdbModelImporter
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

---
## Methods
<a name="method___construct" class="anchor"></a>
#### public __construct() 

```
public __construct(  $config = array()) 
```

**Details:**
* Inherited From: [\PubdbModelImporter](../classes/PubdbModelImporter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $config  |  |




<a name="method_getTable" class="anchor"></a>
#### public getTable() : \JTable

```
public getTable(string  $type = &#039;Block&#039;, string  $prefix = &#039;PubdbTable&#039;, array  $config = array()) : \JTable
```

**Summary**

Returns a reference to the a Table object, always creating it.

**Details:**
* Inherited From: [\PubdbModelImporter](../classes/PubdbModelImporter.md)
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
* Inherited From: [\PubdbModelImporter](../classes/PubdbModelImporter.md)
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

<a name="method_loadFormData" class="anchor"></a>
#### protected loadFormData() : mixed

```
protected loadFormData() : mixed
```

**Summary**

Method to get the data that should be injected in the form.

**Details:**
* Inherited From: [\PubdbModelImporter](../classes/PubdbModelImporter.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
|  |  |

**Returns:** mixed - The data for the form.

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
