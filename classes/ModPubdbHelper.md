# [PubDB](../home.md)

# Class: \ModPubdbHelper
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Helper for mod_pubdb
Helper function for the PubDB component module.

**Description:**

Handles the database queries and publishes the parameter information from the administration.

---
### Constants
* No constants found
---
### Properties
* [private $params](../classes/ModPubdbHelper.md#property_params)
* [private $export_ids](../classes/ModPubdbHelper.md#property_export_ids)
---
### Methods
* [public __construct()](../classes/ModPubdbHelper.md#method___construct)
* [public getParams()](../classes/ModPubdbHelper.md#method_getParams)
* [public getItemList()](../classes/ModPubdbHelper.md#method_getItemList)
* [public getResultFromParams()](../classes/ModPubdbHelper.md#method_getResultFromParams)
* [public getList()](../classes/ModPubdbHelper.md#method_getList)
* [public getAuthorsFromItem()](../classes/ModPubdbHelper.md#method_getAuthorsFromItem)
* [public getState()](../classes/ModPubdbHelper.md#method_getState)
* [public getCitationStyles()](../classes/ModPubdbHelper.md#method_getCitationStyles)
---
### Details
* File: [modules/mod_pubdb/helper.php](../files/modules.mod_pubdb.helper.md)
* Package: com_pubdb\mod_pubdb
* Class Hierarchy:
  * \ModPubdbHelper
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |
---
## Properties
<a name="property_params"></a>
#### private $params : 
---
**Type:** 

**Details:**


<a name="property_export_ids"></a>
#### private $export_ids : 
---
**Type:** 

**Details:**



---
## Methods
<a name="method___construct" class="anchor"></a>
#### public __construct() 

```
public __construct() 
```

**Details:**
* Inherited From: [\ModPubdbHelper](../classes/ModPubdbHelper.md)




<a name="method_getParams" class="anchor"></a>
#### public getParams() 

```
public getParams() 
```

**Details:**
* Inherited From: [\ModPubdbHelper](../classes/ModPubdbHelper.md)




<a name="method_getItemList" class="anchor"></a>
#### public getItemList() : \JDatabaseQuery

```
public getItemList(  $params) : \JDatabaseQuery
```

**Summary**

Build an SQL query to load the list data.

**Details:**
* Inherited From: [\ModPubdbHelper](../classes/ModPubdbHelper.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |

**Returns:** \JDatabaseQuery

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_getResultFromParams" class="anchor"></a>
#### public getResultFromParams() : mixed

```
public getResultFromParams(  $menu_item) : mixed
```

**Summary**

Query database with Back End menu settings to get a pre filtering

**Details:**
* Inherited From: [\ModPubdbHelper](../classes/ModPubdbHelper.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $menu_item  |  |

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_getList" class="anchor"></a>
#### public getList() : array

```
Static public getList(  $params) : array
```

**Summary**

Retrieve component items from the database and create publication list items with citation style

**Details:**
* Inherited From: [\ModPubdbHelper](../classes/ModPubdbHelper.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** array - Array with all the elements

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_getAuthorsFromItem" class="anchor"></a>
#### public getAuthorsFromItem() 

```
public getAuthorsFromItem(  $item) 
```

**Details:**
* Inherited From: [\ModPubdbHelper](../classes/ModPubdbHelper.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  |  |




<a name="method_getState" class="anchor"></a>
#### public getState() : boolean

```
public getState(mixed  $state) : boolean
```

**Summary**

Check if state is set

**Details:**
* Inherited From: [\ModPubdbHelper](../classes/ModPubdbHelper.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $state  | State |

**Returns:** boolean

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_getCitationStyles" class="anchor"></a>
#### public getCitationStyles() : mixed

```
public getCitationStyles() : mixed
```

**Summary**

Get list of all citation styles available

**Details:**
* Inherited From: [\ModPubdbHelper](../classes/ModPubdbHelper.md)

**Returns:** mixed - array with citation style id and name

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |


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
