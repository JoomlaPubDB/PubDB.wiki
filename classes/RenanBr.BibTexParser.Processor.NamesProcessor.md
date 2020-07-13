# [PubDB](../home.md)

# Class: \RenanBr\BibTexParser\Processor\NamesProcessor
### Namespace: [\RenanBr\BibTexParser\Processor](../namespaces/RenanBr.BibTexParser.Processor.md)
---
**Summary:**

Splits names in four parts: First Von Last Jr.

**Description:**

This class includes source code adapted from the Structures_BibTex package,
(c) Elmar Pitschke <elmar.pitschke@gmx.de>, included here under PHP license:
http://www.php.net/license/3_0.txt

---
### Constants
* No constants found
---
### Properties
* [private $tagCoverageList](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md#property_tagCoverageList)
* [private $tagCoverageStrategy](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md#property_tagCoverageStrategy)
---
### Methods
* [public setTagCoverage()](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md#method_setTagCoverage)
* [public __construct()](../classes/RenanBr.BibTexParser.Processor.NamesProcessor.md#method___construct)
* [public __invoke()](../classes/RenanBr.BibTexParser.Processor.NamesProcessor.md#method___invoke)
* [protected getCoveredTags()](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md#method_getCoveredTags)
* [private extractAuthors()](../classes/RenanBr.BibTexParser.Processor.NamesProcessor.md#method_extractAuthors)
* [private determineCase()](../classes/RenanBr.BibTexParser.Processor.NamesProcessor.md#method_determineCase)
---
### Details
* File: [administrator/helpers/vendor/renanbr/bibtex-parser/src/Processor/NamesProcessor.php](../files/administrator.helpers.vendor.renanbr.bibtex-parser.src.Processor.NamesProcessor.md)
* Package: Default
* Class Hierarchy:
  * \RenanBr\BibTexParser\Processor\NamesProcessor
* Uses Traits:
  * [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md)
* See Also:
  * [https://github.com/pear/Structures_BibTex]()
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| author |  | Andre Chalom <andrechalom@gmail.com> |
---
## Properties
<a name="property_tagCoverageList"></a>
#### private $tagCoverageList : array
---
**Type:** array

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md)


<a name="property_tagCoverageStrategy"></a>
#### private $tagCoverageStrategy : string
---
**Type:** string

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md)



---
## Methods
<a name="method_setTagCoverage" class="anchor"></a>
#### public setTagCoverage() 

```
public setTagCoverage(array  $tags, string  $strategy = null) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $tags  | List of tags to be covered |
| <code>string</code> | $strategy  | Can assume "whitelist" (default) or "blacklist" |




<a name="method___construct" class="anchor"></a>
#### public __construct() 

```
public __construct() 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\NamesProcessor](../classes/RenanBr.BibTexParser.Processor.NamesProcessor.md)




<a name="method___invoke" class="anchor"></a>
#### public __invoke() : array

```
public __invoke(array  $entry) : array
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\NamesProcessor](../classes/RenanBr.BibTexParser.Processor.NamesProcessor.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $entry  |  |

**Returns:** array


<a name="method_getCoveredTags" class="anchor"></a>
#### protected getCoveredTags() : array

```
protected getCoveredTags(array  $tags) : array
```

**Summary**

Calculates which tags are covered.

**Description**

The search performed internally is case-insensitive.

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $tags  |  |

**Returns:** array


<a name="method_extractAuthors" class="anchor"></a>
#### private extractAuthors() : array

```
private extractAuthors(string  $entry) : array
```

**Summary**

Extracting the authors.

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\NamesProcessor](../classes/RenanBr.BibTexParser.Processor.NamesProcessor.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $entry  | The entry with the authors |

**Returns:** array - the extracted authors

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| author |  | Elmar Pitschke <elmar.pitschke@gmx.de> |

<a name="method_determineCase" class="anchor"></a>
#### private determineCase() : integer

```
private determineCase(string  $word) : integer
```

**Summary**

Case Determination according to the needs of BibTex.

**Description**

To parse the Author(s) correctly a determination is needed
to get the Case of a word. There are three possible values:
- Upper Case (return value 1)
- Lower Case (return value 0)
- Caseless   (return value -1)

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\NamesProcessor](../classes/RenanBr.BibTexParser.Processor.NamesProcessor.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $word  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \RenanBr\BibTexParser\Exception\ProcessorException |  |

**Returns:** integer - The Case

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| author |  | Elmar Pitschke <elmar.pitschke@gmx.de> |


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
