# [PubDB](../home.md)

# Class: \PubdbRouter
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Class PubdbRouter

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public build()](../classes/PubdbRouter.md#method_build)
* [public parse()](../classes/PubdbRouter.md#method_parse)
---
### Details
* File: [site/router.php](../files/site.router.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\Component\Router\RouterBase]()
  * \PubdbRouter
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 3.3 |  |

---
## Methods
<a name="method_build" class="anchor"></a>
#### public build() : array

```
public build(  $query) : array
```

**Summary**

Build method for URLs
This method is meant to transform the query parameters into a more human
readable form. It is only executed when SEF mode is switched on.

**Details:**
* Inherited From: [\PubdbRouter](../classes/PubdbRouter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $query  |  |

**Returns:** array - The URL arguments to use to assemble the subsequent URL.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 3.3 |  |

<a name="method_parse" class="anchor"></a>
#### public parse() : array

```
public parse(  $segments) : array
```

**Summary**

Parse method for URLs
This method is meant to transform the human readable URL back into
query parameters. It is only executed when SEF mode is switched on.

**Details:**
* Inherited From: [\PubdbRouter](../classes/PubdbRouter.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $segments  |  |

**Returns:** array - The URL attributes to be used by the application.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 3.3 |  |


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
