**Summary:**

Helper for mod_pubdb

---
### Constants
* No constants found
---
### Properties
* [private $params](#property_params)
* [private $export_ids](#property_export_ids)
---
### Methods
* [public __construct()](#method___construct)
* [public getParams()](#method_getParams)
* [public getItemList()](#method_getItemList)
* [public getResultFromParams()](#method_getResultFromParams)
* [public getList()](#method_getList)
* [public getAuthorsFromItem()](#method_getAuthorsFromItem)
* [public getState()](#method_getState)
* [public getCitationStyles()](#method_getCitationStyles)
---
### Details
* File: [helper.php](../files/helper.md)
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
* Inherited From: [\ModPubdbHelper]()




<a name="method_getParams" class="anchor"></a>
#### public getParams() 

```
public getParams() 
```

**Details:**
* Inherited From: [\ModPubdbHelper]()




<a name="method_getItemList" class="anchor"></a>
#### public getItemList() : \JDatabaseQuery

```
public getItemList(  $params) : \JDatabaseQuery
```

**Summary**

Build an SQL query to load the list data.

**Details:**
* Inherited From: [\ModPubdbHelper]()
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
* Inherited From: [\ModPubdbHelper]()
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

Retrieve component items

**Details:**
* Inherited From: [\ModPubdbHelper]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $params  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** array - Array with all the elements


<a name="method_getAuthorsFromItem" class="anchor"></a>
#### public getAuthorsFromItem() 

```
public getAuthorsFromItem(  $item) 
```

**Details:**
* Inherited From: [\ModPubdbHelper]()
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
* Inherited From: [\ModPubdbHelper]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $state  | State |

**Returns:** boolean


<a name="method_getCitationStyles" class="anchor"></a>
#### public getCitationStyles() : mixed

```
public getCitationStyles() : mixed
```

**Summary**

Get list of all citation styles available

**Details:**
* Inherited From: [\ModPubdbHelper]()

**Returns:** mixed - array with citation style id and name