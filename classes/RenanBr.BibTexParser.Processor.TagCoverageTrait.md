# [PubDB](../home.md)

# Class: \RenanBr\BibTexParser\Processor\TagCoverageTrait
### Namespace: [\RenanBr\BibTexParser\Processor](../namespaces/RenanBr.BibTexParser.Processor.md)
---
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
* [protected getCoveredTags()](../classes/RenanBr.BibTexParser.Processor.TagCoverageTrait.md#method_getCoveredTags)
---
### Details
* File: [administrator/helpers/vendor/renanbr/bibtex-parser/src/Processor/TagCoverageTrait.php](../files/administrator.helpers.vendor.renanbr.bibtex-parser.src.Processor.TagCoverageTrait.md)
* Package: Default
* Class Hierarchy:
  * \RenanBr\BibTexParser\Processor\TagCoverageTrait
---
## Properties
<a name="property_tagCoverageList"></a>
#### private $tagCoverageList : array
---
**Type:** array

**Details:**


<a name="property_tagCoverageStrategy"></a>
#### private $tagCoverageStrategy : string
---
**Type:** string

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
