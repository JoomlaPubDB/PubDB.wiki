# [PubDB](../home.md)

# Class: \PubdbModelCitationstyleForm
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Pubdb model.

---
### Constants
* No constants found
---
### Properties
* [private $item](../classes/PubdbModelCitationstyleForm.md#property_item)
---
### Methods
* [public getItem()](../classes/PubdbModelCitationstyleForm.md#method_getItem)
* [public getTable()](../classes/PubdbModelCitationstyleForm.md#method_getTable)
* [public getItemIdByAlias()](../classes/PubdbModelCitationstyleForm.md#method_getItemIdByAlias)
* [public checkin()](../classes/PubdbModelCitationstyleForm.md#method_checkin)
* [public checkout()](../classes/PubdbModelCitationstyleForm.md#method_checkout)
* [public getForm()](../classes/PubdbModelCitationstyleForm.md#method_getForm)
* [public save()](../classes/PubdbModelCitationstyleForm.md#method_save)
* [public delete()](../classes/PubdbModelCitationstyleForm.md#method_delete)
* [public getCanSave()](../classes/PubdbModelCitationstyleForm.md#method_getCanSave)
* [protected populateState()](../classes/PubdbModelCitationstyleForm.md#method_populateState)
* [protected loadFormData()](../classes/PubdbModelCitationstyleForm.md#method_loadFormData)
---
### Details
* File: [site/models/citationstyleform.php](../files/site.models.citationstyleform.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\MVC\Model\FormModel]()
  * \PubdbModelCitationstyleForm
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |
---
## Properties
<a name="property_item"></a>
#### private $item : 
---
**Type:** 

**Details:**



---
## Methods
<a name="method_getItem" class="anchor"></a>
#### public getItem() : Object&amp;#124;boolean

```
public getItem(integer  $id = null) : Object&amp;#124;boolean
```

**Summary**

Method to get an ojbect.

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>integer</code> | $id  | The id of the object to get. |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** Object&#124;boolean - Object on success, false on failure.


<a name="method_getTable" class="anchor"></a>
#### public getTable() : \JTable&amp;#124;boolean

```
public getTable(string  $type = &#039;Citationstyle&#039;, string  $prefix = &#039;PubdbTable&#039;, array  $config = array()) : \JTable&amp;#124;boolean
```

**Summary**

Method to get the table

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $type  | Name of the JTable class |
| <code>string</code> | $prefix  | Optional prefix for the table class name |
| <code>array</code> | $config  | Optional configuration array for JTable object |

**Returns:** \JTable&#124;boolean - JTable if found, boolean false on failure


<a name="method_getItemIdByAlias" class="anchor"></a>
#### public getItemIdByAlias() : integer

```
public getItemIdByAlias(string  $alias) : integer
```

**Summary**

Get an item by alias

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $alias  | Alias string |

**Returns:** integer - Element id


<a name="method_checkin" class="anchor"></a>
#### public checkin() : boolean

```
public checkin(integer  $id = null) : boolean
```

**Summary**

Method to check in an item.

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>integer</code> | $id  | The id of the row to check out. |

**Returns:** boolean - True on success, false on failure.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_checkout" class="anchor"></a>
#### public checkout() : boolean

```
public checkout(integer  $id = null) : boolean
```

**Summary**

Method to check out an item for editing.

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>integer</code> | $id  | The id of the row to check out. |

**Returns:** boolean - True on success, false on failure.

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

Method to get the profile form.

**Description**

The base form is loaded from XML

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $data  | An optional array of data for the form to interogate. |
| <code>boolean</code> | $loadData  | True if the form is to load its own data (default case), false if not. |

**Returns:** \JForm - A JForm object on success, false on failure

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_save" class="anchor"></a>
#### public save() : boolean

```
public save(array  $data) : boolean
```

**Summary**

Method to save the form data.

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $data  | The form data |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** boolean

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_delete" class="anchor"></a>
#### public delete() : integer

```
public delete(integer  $pk) : integer
```

**Summary**

Method to delete data

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>integer</code> | $pk  | Item primary key |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** integer - The id of the deleted item

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_getCanSave" class="anchor"></a>
#### public getCanSave() : boolean

```
public getCanSave() : boolean
```

**Summary**

Check if data can be saved

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)

**Returns:** boolean


<a name="method_populateState" class="anchor"></a>
#### protected populateState() : void

```
protected populateState() : void
```

**Summary**

Method to auto-populate the model state.

**Description**

Note. Calling getState in this method will result in recursion.

**Details:**
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** void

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
* Inherited From: [\PubdbModelCitationstyleForm](../classes/PubdbModelCitationstyleForm.md)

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
