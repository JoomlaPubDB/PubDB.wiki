# [PubDB](../home.md)

# Class: \PubdbControllerLiterature
### Namespace: [\](../namespaces/default)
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
* [public __construct()](../PubdbControllerLiterature.md#method___construct)
* [public save()](../PubdbControllerLiterature.md#method_save)
* [private checkForNewPerson()](../PubdbControllerLiterature.md#method_checkForNewPerson)
* [private checkForNewPublisher()](../PubdbControllerLiterature.md#method_checkForNewPublisher)
* [private checkForNewKeyword()](../PubdbControllerLiterature.md#method_checkForNewKeyword)
* [private checkForNewPeriodical()](../PubdbControllerLiterature.md#method_checkForNewPeriodical)
* [private checkForNewSeriesTitle()](../PubdbControllerLiterature.md#method_checkForNewSeriesTitle)
---
### Details
* File: [administrator/controllers/literature.php](../files/administrator.controllers.literature)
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
* Inherited From: [\PubdbControllerLiterature](../PubdbControllerLiterature)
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
* Inherited From: [\PubdbControllerLiterature](../PubdbControllerLiterature)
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
#### private checkForNewPerson() : integer

```
private checkForNewPerson(  $person) : integer
```

**Summary**

Check if new Person already exists and insert new one. Return person id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../PubdbControllerLiterature)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $person  | stdClass person object |

**Returns:** integer - id of the person

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkForNewPublisher" class="anchor"></a>
#### private checkForNewPublisher() : integer

```
private checkForNewPublisher(  $publisher) : integer
```

**Summary**

Check if new Publisher already exists and insert new one. Return publisher id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../PubdbControllerLiterature)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $publisher  | stdClass publisher object |

**Returns:** integer - id of publisher

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkForNewKeyword" class="anchor"></a>
#### private checkForNewKeyword() : integer

```
private checkForNewKeyword(  $keyword) : integer
```

**Summary**

Check if new Keyword already exists and insert new one. Return keyword id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../PubdbControllerLiterature)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $keyword  | stdClass keyword objects |

**Returns:** integer - id of keyword

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkForNewPeriodical" class="anchor"></a>
#### private checkForNewPeriodical() : integer

```
private checkForNewPeriodical(  $periodical) : integer
```

**Summary**

Check if new Periodical already exists and insert new one. Return periodical id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../PubdbControllerLiterature)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $periodical  | stdClass periodical objects |

**Returns:** integer - id of keyword

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.7 |  |

<a name="method_checkForNewSeriesTitle" class="anchor"></a>
#### private checkForNewSeriesTitle() : integer

```
private checkForNewSeriesTitle(  $seriesTitle) : integer
```

**Summary**

Check if new Series Title already exists and insert new one. Return series title id in both cases.

**Details:**
* Inherited From: [\PubdbControllerLiterature](../PubdbControllerLiterature)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $seriesTitle  | stdClass series title objects |

**Returns:** integer - id of keyword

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
