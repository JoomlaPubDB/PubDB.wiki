# [PubDB](../home.md)

# Class: \PubdbTablecitationstyle
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

citationstyle Table class

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public __construct()](../classes/PubdbTablecitationstyle.md#method___construct)
* [public bind()](../classes/PubdbTablecitationstyle.md#method_bind)
* [public check()](../classes/PubdbTablecitationstyle.md#method_check)
* [public publish()](../classes/PubdbTablecitationstyle.md#method_publish)
* [public delete()](../classes/PubdbTablecitationstyle.md#method_delete)
* [protected _getAssetName()](../classes/PubdbTablecitationstyle.md#method__getAssetName)
* [protected _getAssetParentId()](../classes/PubdbTablecitationstyle.md#method__getAssetParentId)
* [private isUnique()](../classes/PubdbTablecitationstyle.md#method_isUnique)
* [private JAccessRulestoArray()](../classes/PubdbTablecitationstyle.md#method_JAccessRulestoArray)
---
### Details
* File: [administrator/tables/citationstyle.php](../files/administrator.tables.citationstyle.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\Table\Table]()
  * \PubdbTablecitationstyle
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
public __construct(  $db) 
```

**Summary**

Constructor

**Details:**
* Inherited From: [\PubdbTablecitationstyle](../classes/PubdbTablecitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $db  |  |




<a name="method_bind" class="anchor"></a>
#### public bind() : null&amp;#124;string

```
public bind(array  $array, mixed  $ignore = &#039;&#039;) : null&amp;#124;string
```

**Summary**

Overloaded bind function to pre-process the params.

**Details:**
* Inherited From: [\PubdbTablecitationstyle](../classes/PubdbTablecitationstyle.md)
* See Also:
 * [\JTable:bind]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $array  | Named array |
| <code>mixed</code> | $ignore  | Optional array or list of parameters to ignore |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** null&#124;string - null is operation was satisfactory, otherwise returns an error

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.5 |  |

<a name="method_check" class="anchor"></a>
#### public check() : boolean

```
public check() : boolean
```

**Summary**

Overloaded check function

**Details:**
* Inherited From: [\PubdbTablecitationstyle](../classes/PubdbTablecitationstyle.md)

**Returns:** boolean


<a name="method_publish" class="anchor"></a>
#### public publish() : boolean

```
public publish(mixed  $pks = null, integer  $state = 1, integer  $userId) : boolean
```

**Summary**

Method to set the publishing state for a row or list of rows in the database
table.  The method respects checked out rows by other users and will attempt
to checkin rows that it can after adjustments are made.

**Details:**
* Inherited From: [\PubdbTablecitationstyle](../classes/PubdbTablecitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $pks  | An optional array of primary key values to update.  If not
                           set the instance property value is used. |
| <code>integer</code> | $state  | The publishing state. eg. [0 = unpublished, 1 = published] |
| <code>integer</code> | $userId  | The user id of the user performing the operation. |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** boolean - True on success.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.0.4 |  |

<a name="method_delete" class="anchor"></a>
#### public delete() : boolean

```
public delete(mixed  $pk = null) : boolean
```

**Summary**

Delete a record by id

**Details:**
* Inherited From: [\PubdbTablecitationstyle](../classes/PubdbTablecitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $pk  | Primary key value to delete. Optional |

**Returns:** boolean


<a name="method__getAssetName" class="anchor"></a>
#### protected _getAssetName() : string

```
protected _getAssetName() : string
```

**Summary**

Define a namespaced asset name for inclusion in the #__assets table

**Details:**
* Inherited From: [\PubdbTablecitationstyle](../classes/PubdbTablecitationstyle.md)
* See Also:
 * [\Joomla\CMS\Table\Table::_getAssetName]()

**Returns:** string - The asset name


<a name="method__getAssetParentId" class="anchor"></a>
#### protected _getAssetParentId() : mixed

```
protected _getAssetParentId(\JTable  $table = null, integer  $id = null) : mixed
```

**Summary**

Returns the parent asset's id. If you have a tree structure, retrieve the parent's id using the external key field

**Details:**
* Inherited From: [\PubdbTablecitationstyle](../classes/PubdbTablecitationstyle.md)
* See Also:
 * [\Joomla\CMS\Table\Table::_getAssetParentId]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>\JTable</code> | $table  | Table name |
| <code>integer</code> | $id  | Id |

**Returns:** mixed - The id on success, false on failure.


<a name="method_isUnique" class="anchor"></a>
#### private isUnique() : boolean

```
private isUnique(string  $field) : boolean
```

**Summary**

Check if a field is unique

**Details:**
* Inherited From: [\PubdbTablecitationstyle](../classes/PubdbTablecitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $field  | Name of the field |

**Returns:** boolean - True if unique


<a name="method_JAccessRulestoArray" class="anchor"></a>
#### private JAccessRulestoArray() : array

```
private JAccessRulestoArray(array  $jaccessrules) : array
```

**Summary**

This function convert an array of JAccessRule objects into an rules array.

**Details:**
* Inherited From: [\PubdbTablecitationstyle](../classes/PubdbTablecitationstyle.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $jaccessrules  | An array of JAccessRule objects. |

**Returns:** array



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
