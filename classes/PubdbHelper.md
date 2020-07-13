# [PubDB](../home.md)

# Class: \PubdbHelper
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Pubdb helper.

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public addSubmenu()](../classes/PubdbHelper.md#method_addSubmenu)
* [public getFiles()](../classes/PubdbHelper.md#method_getFiles)
* [public getActions()](../classes/PubdbHelper.md#method_getActions)
---
### Details
* File: [administrator/helpers/PubdbHelper.php](../files/administrator.helpers.PubdbHelper.md)
* Package: Com_Pubdb
* Class Hierarchy:
  * \PubdbHelper
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

---
## Methods
<a name="method_addSubmenu" class="anchor"></a>
#### public addSubmenu() : void

```
Static public addSubmenu(string  $vName = &#039;&#039;) : void
```

**Summary**

Configure the Linkbar in the adminstration Back End

**Details:**
* Inherited From: [\PubdbHelper](../classes/PubdbHelper.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $vName  | string |

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_getFiles" class="anchor"></a>
#### public getFiles() : array

```
Static public getFiles(integer  $pk, string  $table, string  $field) : array
```

**Summary**

Gets the files attached to an item

**Details:**
* Inherited From: [\PubdbHelper](../classes/PubdbHelper.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>integer</code> | $pk  | The item's id |
| <code>string</code> | $table  | The table's name |
| <code>string</code> | $field  | The field's name |

**Returns:** array - The files

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.5 |

<a name="method_getActions" class="anchor"></a>
#### public getActions() : \JObject

```
Static public getActions() : \JObject
```

**Summary**

Gets a list of the actions that can be performed.

**Details:**
* Inherited From: [\PubdbHelper](../classes/PubdbHelper.md)

**Returns:** \JObject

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
