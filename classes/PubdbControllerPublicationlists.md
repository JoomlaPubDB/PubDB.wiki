# [PubDB](../home.md)

# Class: \PubdbControllerPublicationlists
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Publicationlists list controller class.

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public display()](../classes/PubdbController.md#method_display)
* [public getModel()](../classes/PubdbControllerPublicationlists.md#method_getModel)
* [public export()](../classes/PubdbControllerPublicationlists.md#method_export)
---
### Details
* File: [site/controllers/publicationlists.php](../files/site.controllers.publicationlists.md)
* Package: Com_Pubdb
* Class Hierarchy:  
  * [\Joomla\CMS\MVC\Controller\BaseController]()
  * [\PubdbController](../classes/PubdbController.md)
  * \PubdbControllerPublicationlists
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

---
## Methods
<a name="method_display" class="anchor"></a>
#### public display() : \JController

```
public display(boolean  $cachable = false, mixed  $urlparams = false) : \JController
```

**Summary**

Method to display a view.

**Details:**
* Inherited From: [\PubdbController](../classes/PubdbController.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>boolean</code> | $cachable  | If true, the view output will be cached |
| <code>mixed</code> | $urlparams  | An array of safe url parameters and their variable types, for valid values see {@link JFilterInput::clean()}. |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** \JController - This object to support chaining.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.5 |  |

<a name="method_getModel" class="anchor"></a>
#### public getModel() : object

```
public getModel(string  $name = &#039;Publicationlists&#039;, string  $prefix = &#039;PubdbModel&#039;, array  $config = array()) : object
```

**Summary**

Proxy for getModel.

**Details:**
* Inherited From: [\PubdbControllerPublicationlists](../classes/PubdbControllerPublicationlists.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | The model name. Optional. |
| <code>string</code> | $prefix  | The class prefix. Optional |
| <code>array</code> | $config  | Configuration array for model. Optional |

**Returns:** object - The model

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_export" class="anchor"></a>
#### public export() 

```
public export() 
```

**Summary**

Export Task to enable downloading a BibTex file in the publication list site.

**Details:**
* Inherited From: [\PubdbControllerPublicationlists](../classes/PubdbControllerPublicationlists.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |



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
