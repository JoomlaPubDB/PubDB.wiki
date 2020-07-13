# [PubDB](../home.md)

# Class: \PubdbLiteraturesCitation
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Class PubdbLiteraturesCitation

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public generateFormattedStings()](../classes/PubdbLiteraturesCitation.md#method_generateFormattedStings)
* [private generateFormattedString()](../classes/PubdbLiteraturesCitation.md#method_generateFormattedString)
* [private getFormattedBlock()](../classes/PubdbLiteraturesCitation.md#method_getFormattedBlock)
* [private getPatternFromDb()](../classes/PubdbLiteraturesCitation.md#method_getPatternFromDb)
* [private getRefIdFromDb()](../classes/PubdbLiteraturesCitation.md#method_getRefIdFromDb)
---
### Details
* File: [administrator/helpers/PubdbLiteraturesCitation.php](../files/administrator.helpers.PubdbLiteraturesCitation.md)
* Package: Com_Pubdb
* Class Hierarchy:
  * \PubdbLiteraturesCitation
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

---
## Methods
<a name="method_generateFormattedStings" class="anchor"></a>
#### public generateFormattedStings() : array

```
public generateFormattedStings(  $patternId,   $literatureList) : array
```

**Summary**

Generates formatted String in citation style format
for each entry in literature list

**Details:**
* Inherited From: [\PubdbLiteraturesCitation](../classes/PubdbLiteraturesCitation.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $patternId  |  |
| <code></code> | $literatureList  |  |

**Returns:** array - String[] with formatted strings in citation style format

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.1 |  |

<a name="method_generateFormattedString" class="anchor"></a>
#### private generateFormattedString() : String

```
private generateFormattedString(  $pattern,   $literatureEntry) : String
```

**Summary**

Generates formatted String in citation style format
for given entry. Global variable Blocks need to be filled before.

**Details:**
* Inherited From: [\PubdbLiteraturesCitation](../classes/PubdbLiteraturesCitation.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $pattern  |  |
| <code></code> | $literatureEntry  |  |

**Returns:** String - literature string in citation style format

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.1 |  |

<a name="method_getFormattedBlock" class="anchor"></a>
#### private getFormattedBlock() : String

```
private getFormattedBlock(  $block,   $literatureEntry) : String
```

**Summary**

Format block

**Details:**
* Inherited From: [\PubdbLiteraturesCitation](../classes/PubdbLiteraturesCitation.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $block  | String block to be formatted |
| <code></code> | $literatureEntry  | stdClass literature entry to get data from |

**Returns:** String - formatted block

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.1 |  |

<a name="method_getPatternFromDb" class="anchor"></a>
#### private getPatternFromDb() : \json

```
private getPatternFromDb(  $citation_style_id) : \json
```

**Summary**

Get citation style from DB

**Details:**
* Inherited From: [\PubdbLiteraturesCitation](../classes/PubdbLiteraturesCitation.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $citation_style_id  | int Id of the citation style |

**Returns:** \json - Pattern of the citation style

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.1 |  |

<a name="method_getRefIdFromDb" class="anchor"></a>
#### private getRefIdFromDb() : integer

```
private getRefIdFromDb(  $refTypeName) : integer
```

**Summary**

Get reference type id by name

**Details:**
* Inherited From: [\PubdbLiteraturesCitation](../classes/PubdbLiteraturesCitation.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $refTypeName  | String reference type name |

**Returns:** integer - reference type id

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.0.1 |  |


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
