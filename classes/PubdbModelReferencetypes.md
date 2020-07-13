# [PubDB](../home.md)

# Class: \PubdbModelReferencetypes
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Methods supporting a list of Pubdb records.

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public __construct()](../classes/PubdbModelReferencetypes.md#method___construct)
* [public getItems()](../classes/PubdbModelReferencetypes.md#method_getItems)
* [protected populateState()](../classes/PubdbModelReferencetypes.md#method_populateState)
* [protected getStoreId()](../classes/PubdbModelReferencetypes.md#method_getStoreId)
* [protected getListQuery()](../classes/PubdbModelReferencetypes.md#method_getListQuery)
---
### Details
* File: [administrator/models/referencetypes.php](../files/administrator.models.referencetypes.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\MVC\Model\ListModel]()
  * \PubdbModelReferencetypes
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
public __construct(array  $config = array()) 
```

**Summary**

Constructor.

**Details:**
* Inherited From: [\PubdbModelReferencetypes](../classes/PubdbModelReferencetypes.md)
* See Also:
 * [\JController]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $config  | An optional associative array of configuration settings. |



##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_getItems" class="anchor"></a>
#### public getItems() : mixed

```
public getItems() : mixed
```

**Summary**

Get an array of data items

**Details:**
* Inherited From: [\PubdbModelReferencetypes](../classes/PubdbModelReferencetypes.md)

**Returns:** mixed - Array of data items on success, false on failure.


<a name="method_populateState" class="anchor"></a>
#### protected populateState() : void

```
protected populateState(string  $ordering = null, string  $direction = null) : void
```

**Summary**

Method to auto-populate the model state.

**Description**

Note. Calling getState in this method will result in recursion.

**Details:**
* Inherited From: [\PubdbModelReferencetypes](../classes/PubdbModelReferencetypes.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $ordering  | Elements order |
| <code>string</code> | $direction  | Order direction |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** void


<a name="method_getStoreId" class="anchor"></a>
#### protected getStoreId() : string

```
protected getStoreId(string  $id = &#039;&#039;) : string
```

**Summary**

Method to get a store id based on model configuration state.

**Description**

This is necessary because the model is used by the component and
different modules that might need different sets of data or different
ordering requirements.

**Details:**
* Inherited From: [\PubdbModelReferencetypes](../classes/PubdbModelReferencetypes.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $id  | A prefix for the store id. |

**Returns:** string - A store id.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_getListQuery" class="anchor"></a>
#### protected getListQuery() : \JDatabaseQuery

```
protected getListQuery() : \JDatabaseQuery
```

**Summary**

Build an SQL query to load the list data.

**Details:**
* Inherited From: [\PubdbModelReferencetypes](../classes/PubdbModelReferencetypes.md)

**Returns:** \JDatabaseQuery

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
