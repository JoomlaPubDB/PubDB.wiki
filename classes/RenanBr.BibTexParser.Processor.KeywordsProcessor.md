# [PubDB](../home.md)

# Class: \RenanBr\BibTexParser\Processor\KeywordsProcessor
### Namespace: [\RenanBr\BibTexParser\Processor](../namespaces/RenanBr.BibTexParser.Processor)
---
**Summary:**

Splits tags contents as array.

---
### Constants
* No constants found
---
### Properties
* [private $tagCoverageList](../RenanBr.BibTexParser.Processor.TagCoverageTrait.md#property_tagCoverageList)
* [private $tagCoverageStrategy](../RenanBr.BibTexParser.Processor.TagCoverageTrait.md#property_tagCoverageStrategy)
---
### Methods
* [public setTagCoverage()](../RenanBr.BibTexParser.Processor.TagCoverageTrait.md#method_setTagCoverage)
* [public __construct()](../RenanBr.BibTexParser.Processor.KeywordsProcessor.md#method___construct)
* [public __invoke()](../RenanBr.BibTexParser.Processor.KeywordsProcessor.md#method___invoke)
* [protected getCoveredTags()](../RenanBr.BibTexParser.Processor.TagCoverageTrait.md#method_getCoveredTags)
---
### Details
* File: [administrator/helpers/vendor/renanbr/bibtex-parser/src/Processor/KeywordsProcessor.php](../files/administrator.helpers.vendor.renanbr.bibtex-parser.src.Processor.KeywordsProcessor)
* Package: Default
* Class Hierarchy:
  * \RenanBr\BibTexParser\Processor\KeywordsProcessor
* Uses Traits:
  * [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../RenanBr.BibTexParser.Processor.TagCoverageTrait)
---
## Properties
<a name="property_tagCoverageList"></a>
#### private $tagCoverageList : array
---
**Type:** array

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../RenanBr.BibTexParser.Processor.TagCoverageTrait)


<a name="property_tagCoverageStrategy"></a>
#### private $tagCoverageStrategy : string
---
**Type:** string

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../RenanBr.BibTexParser.Processor.TagCoverageTrait)



---
## Methods
<a name="method_setTagCoverage" class="anchor"></a>
#### public setTagCoverage() 

```
public setTagCoverage(array  $tags, string  $strategy = null) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../RenanBr.BibTexParser.Processor.TagCoverageTrait)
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
* Inherited From: [\RenanBr\BibTexParser\Processor\KeywordsProcessor](../RenanBr.BibTexParser.Processor.KeywordsProcessor)




<a name="method___invoke" class="anchor"></a>
#### public __invoke() : array

```
public __invoke(array  $entry) : array
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Processor\KeywordsProcessor](../RenanBr.BibTexParser.Processor.KeywordsProcessor)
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
* Inherited From: [\RenanBr\BibTexParser\Processor\TagCoverageTrait](../RenanBr.BibTexParser.Processor.TagCoverageTrait)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $tags  |  |

**Returns:** array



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
