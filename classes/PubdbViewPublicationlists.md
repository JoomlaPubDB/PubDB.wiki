# [PubDB](../home.md)

# Class: \PubdbViewPublicationlists
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

View class for a list of Pubdb.

---
### Constants
* No constants found
---
### Properties
* [protected $items](../classes/PubdbViewPublicationlists.md#property_items)
* [protected $pagination](../classes/PubdbViewPublicationlists.md#property_pagination)
* [protected $state](../classes/PubdbViewPublicationlists.md#property_state)
* [protected $params](../classes/PubdbViewPublicationlists.md#property_params)
---
### Methods
* [public display()](../classes/PubdbViewPublicationlists.md#method_display)
* [public getState()](../classes/PubdbViewPublicationlists.md#method_getState)
* [public getCitationStyles()](../classes/PubdbViewPublicationlists.md#method_getCitationStyles)
* [protected _prepareDocument()](../classes/PubdbViewPublicationlists.md#method__prepareDocument)
---
### Details
* File: [site/views/publicationlists/view.html.php](../files/site.views.publicationlists.view.html.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\MVC\View\HtmlView]()
  * \PubdbViewPublicationlists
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


<a name="property_params"></a>
#### protected $params : 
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
* Inherited From: [\PubdbViewPublicationlists](../classes/PubdbViewPublicationlists.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $tpl  | Template name |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_getState" class="anchor"></a>
#### public getState() : boolean

```
public getState(mixed  $state) : boolean
```

**Summary**

Check if state is set

**Details:**
* Inherited From: [\PubdbViewPublicationlists](../classes/PubdbViewPublicationlists.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $state  | State |

**Returns:** boolean

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_getCitationStyles" class="anchor"></a>
#### public getCitationStyles() : mixed

```
public getCitationStyles() : mixed
```

**Summary**

Get list of all citation styles available

**Details:**
* Inherited From: [\PubdbViewPublicationlists](../classes/PubdbViewPublicationlists.md)

**Returns:** mixed - array with citation style id and name

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method__prepareDocument" class="anchor"></a>
#### protected _prepareDocument() : void

```
protected _prepareDocument() : void
```

**Summary**

Prepares the document

**Details:**
* Inherited From: [\PubdbViewPublicationlists](../classes/PubdbViewPublicationlists.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |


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
