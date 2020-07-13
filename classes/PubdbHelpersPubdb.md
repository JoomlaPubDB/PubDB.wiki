# [PubDB](../home.md)

# Class: \PubdbHelpersPubdb
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Class PubdbFrontendHelper

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public getModel()](../classes/PubdbHelpersPubdb.md#method_getModel)
* [public getFiles()](../classes/PubdbHelpersPubdb.md#method_getFiles)
* [public canUserEdit()](../classes/PubdbHelpersPubdb.md#method_canUserEdit)
---
### Details
* File: [site/helpers/pubdb.php](../files/site.helpers.pubdb.md)
* Package: Com_Pubdb
* Class Hierarchy:
  * \PubdbHelpersPubdb
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

---
## Methods
<a name="method_getModel" class="anchor"></a>
#### public getModel() : null&amp;#124;object

```
Static public getModel(string  $name) : null&amp;#124;object
```

**Summary**

Get an instance of the named model

**Details:**
* Inherited From: [\PubdbHelpersPubdb](../classes/PubdbHelpersPubdb.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Model name |

**Returns:** null&#124;object


<a name="method_getFiles" class="anchor"></a>
#### public getFiles() : array

```
Static public getFiles(integer  $pk, string  $table, string  $field) : array
```

**Summary**

Gets the files attached to an item

**Details:**
* Inherited From: [\PubdbHelpersPubdb](../classes/PubdbHelpersPubdb.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>integer</code> | $pk  | The item's id |
| <code>string</code> | $table  | The table's name |
| <code>string</code> | $field  | The field's name |

**Returns:** array - The files


<a name="method_canUserEdit" class="anchor"></a>
#### public canUserEdit() : boolean

```
Static public canUserEdit(mixed  $item) : boolean
```

**Summary**

Gets the edit permission for an user

**Details:**
* Inherited From: [\PubdbHelpersPubdb](../classes/PubdbHelpersPubdb.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $item  | The item |

**Returns:** boolean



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
