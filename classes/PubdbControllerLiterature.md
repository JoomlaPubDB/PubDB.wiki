# [PubDB](../home.md)

# Class: \PubdbControllerLiterature
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Literature controller class.

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public __construct()](../classes/PubdbControllerLiterature.md#method___construct)
* [public save()](../classes/PubdbControllerLiterature.md#method_save)
* [private checkForNewPerson()](../classes/PubdbControllerLiterature.md#method_checkForNewPerson)
* [private checkForNewPublisher()](../classes/PubdbControllerLiterature.md#method_checkForNewPublisher)
* [private checkForNewKeyword()](../classes/PubdbControllerLiterature.md#method_checkForNewKeyword)
* [private checkForNewPeriodical()](../classes/PubdbControllerLiterature.md#method_checkForNewPeriodical)
* [private checkForNewSeriesTitle()](../classes/PubdbControllerLiterature.md#method_checkForNewSeriesTitle)
---
### Details
* File: [administrator/controllers/literature.php](../files/administrator.controllers.literature.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\MVC\Controller\FormController]()
  * \PubdbControllerLiterature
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
public __construct() 
```

**Summary**

Constructor

**Details:**
* Inherited From: [\PubdbControllerLiterature](../classes/PubdbControllerLiterature.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |




<a name="method_save" class="anchor"></a>
#### public save() : boolean

```
public save(null  $key = null, null  $urlVar = null) : boolean
```

**Summary**

Override default save function to get the author sub form.

**Description**

Create new authors or get the id if they already exist and override / merge with real author field.
Return / call parent save function to use joomla defaults.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../classes/PubdbControllerLiterature.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>null</code> | $key  |  |
| <code>null</code> | $urlVar  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** boolean

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkForNewPerson" class="anchor"></a>
#### private checkForNewPerson() : mixed

```
private checkForNewPerson(  $author) : mixed
```

**Summary**

Check if new Person already exists and insert new one. Return person id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../classes/PubdbControllerLiterature.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $author  |  |

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkForNewPublisher" class="anchor"></a>
#### private checkForNewPublisher() : mixed

```
private checkForNewPublisher(  $publisher) : mixed
```

**Summary**

Check if new Publisher already exists and insert new one. Return publisher id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../classes/PubdbControllerLiterature.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $publisher  |  |

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkForNewKeyword" class="anchor"></a>
#### private checkForNewKeyword() : mixed

```
private checkForNewKeyword(  $keyword) : mixed
```

**Summary**

Check if new Keyword already exists and insert new one. Return keyword id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../classes/PubdbControllerLiterature.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $keyword  |  |

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkForNewPeriodical" class="anchor"></a>
#### private checkForNewPeriodical() : mixed

```
private checkForNewPeriodical(  $periodical) : mixed
```

**Summary**

Check if new Periodical already exists and insert new one. Return periodical id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../classes/PubdbControllerLiterature.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $periodical  |  |

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkForNewSeriesTitle" class="anchor"></a>
#### private checkForNewSeriesTitle() : mixed

```
private checkForNewSeriesTitle(  $seriesTitle) : mixed
```

**Summary**

Check if new Series Title already exists and insert new one. Return series title id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../classes/PubdbControllerLiterature.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $seriesTitle  |  |

**Returns:** mixed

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
