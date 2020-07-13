# [PubDB](../home.md)

# Class: \PubdbViewPublishers
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

View class for a list of Pubdb.

---
### Constants
* No constants found
---
### Properties
* [protected $items](../classes/PubdbViewPublishers.md#property_items)
* [protected $pagination](../classes/PubdbViewPublishers.md#property_pagination)
* [protected $state](../classes/PubdbViewPublishers.md#property_state)
---
### Methods
* [public display()](../classes/PubdbViewPublishers.md#method_display)
* [public getState()](../classes/PubdbViewPublishers.md#method_getState)
* [protected addToolbar()](../classes/PubdbViewPublishers.md#method_addToolbar)
* [protected getSortFields()](../classes/PubdbViewPublishers.md#method_getSortFields)
---
### Details
* File: [administrator/views/publishers/view.html.php](../files/administrator.views.publishers.view.html.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\MVC\View\HtmlView]()
  * \PubdbViewPublishers
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |
---
## Properties
<a name="property_items"></a>
#### protected $items : 
---
**Type:** 

**Details:**


<a name="property_pagination"></a>
#### protected $pagination : 
---
**Type:** 

**Details:**


<a name="property_state"></a>
#### protected $state : 
---
**Type:** 

**Details:**



---
## Methods
<a name="method_display" class="anchor"></a>
#### public display() : void

```
public display(string  $tpl = null) : void
```

**Summary**

Display the view

**Details:**
* Inherited From: [\PubdbViewPublishers](../classes/PubdbViewPublishers.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $tpl  | Template name |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** void


<a name="method_getState" class="anchor"></a>
#### public getState() : boolean

```
public getState(mixed  $state) : boolean
```

**Summary**

Check if state is set

**Details:**
* Inherited From: [\PubdbViewPublishers](../classes/PubdbViewPublishers.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $state  | State |

**Returns:** boolean


<a name="method_addToolbar" class="anchor"></a>
#### protected addToolbar() : void

```
protected addToolbar() : void
```

**Summary**

Add the page title and toolbar.

**Details:**
* Inherited From: [\PubdbViewPublishers](../classes/PubdbViewPublishers.md)

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_getSortFields" class="anchor"></a>
#### protected getSortFields() : void

```
protected getSortFields() : void
```

**Summary**

Method to order fields

**Details:**
* Inherited From: [\PubdbViewPublishers](../classes/PubdbViewPublishers.md)

**Returns:** void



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
