# [PubDB](../home.md)

# Class: \RenanBr\BibTexParser\Processor\LatexToUnicodeProcessor
### Namespace: [\RenanBr\BibTexParser\Processor](../namespaces/RenanBr.BibTexParser.Processor.md)
---
**Summary:**

Translates LaTeX texts to unicode.

---
### Constants
* No constants found
---
### Properties
* [private $tagCoverageList](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md#property_tagCoverageList)
* [private $tagCoverageStrategy](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md#property_tagCoverageStrategy)
* [private $pandoc](../classes/RenanBr.BibTexParser.Processor.LatexToUnicodeProcessor.md#property_pandoc)
---
### Methods
* [public setTagCoverage()](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md#method_setTagCoverage)
* [public __invoke()](../classes/RenanBr.BibTexParser.Processor.LatexToUnicodeProcessor.md#method___invoke)
* [protected getCoveredTags()](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md#method_getCoveredTags)
* [private decode()](../classes/RenanBr.BibTexParser.Processor.LatexToUnicodeProcessor.md#method_decode)
---
### Details
* File: [administrator/helpers/vendor/renanbr/bibtex-parser/src/Processor/LatexToUnicodeProcessor.php](../files/administrator.helpers.vendor.renanbr.bibtex-parser.src.Processor.LatexToUnicodeProcessor.md)
* Package: Default
* Class Hierarchy:
  * \RenanBr\BibTexParser\Processor\LatexToUnicodeProcessor
* Uses Traits:
  * [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md)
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


<a name="property_pandoc"></a>
#### private $pandoc : null|\Pandoc\Pandoc
---
**Type:** null|\Pandoc\Pandoc

**Details:**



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




<a name="method___invoke" class="anchor"></a>
#### public __invoke() : array

```
public __invoke(array  $entry) : array
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\LatexToUnicodeProcessor](../classes/RenanBr.BibTexParser.Processor.LatexToUnicodeProcessor.md)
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


<a name="method_decode" class="anchor"></a>
#### private decode() : string

```
private decode(mixed  $text) : string
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\LatexToUnicodeProcessor](../classes/RenanBr.BibTexParser.Processor.LatexToUnicodeProcessor.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $text  |  |

**Returns:** string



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
