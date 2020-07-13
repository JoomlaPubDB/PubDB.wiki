# [PubDB](../home.md)

# Class: \RenanBr\BibTexParser\Test\DummyListener
### Namespace: [\RenanBr\BibTexParser\Test](../namespaces/RenanBr.BibTexParser.Test.md)
---
---
### Constants
* No constants found
---
### Properties
* [public $calls](../classes/RenanBr.BibTexParser.Test.DummyListener.md#property_calls)
---
### Methods
* [public bibTexUnitFound()](../classes/RenanBr.BibTexParser.Test.DummyListener.md#method_bibTexUnitFound)
---
### Details
* File: [administrator/helpers/vendor/renanbr/bibtex-parser/tests/DummyListener.php](../files/administrator.helpers.vendor.renanbr.bibtex-parser.tests.DummyListener.md)
* Package: Default
* Class Hierarchy:
  * \RenanBr\BibTexParser\Test\DummyListener
* Implements:
  * [\RenanBr\BibTexParser\ListenerInterface](../classes/RenanBr.BibTexParser.ListenerInterface.md)
---
## Properties
<a name="property_calls"></a>
#### public $calls : 
---
**Type:** 

**Details:**



---
## Methods
<a name="method_bibTexUnitFound" class="anchor"></a>
#### public bibTexUnitFound() 

```
public bibTexUnitFound(string  $text, string  $type, array  $context) 
```

**Summary**

Called when an unit is found.

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Test\DummyListener](../classes/RenanBr.BibTexParser.Test.DummyListener.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $text  | The original content of the unit found.
                       Escape character will not be sent. |
| <code>string</code> | $type  | The type of unit found.
                       It can assume one of Parser's constant value. |
| <code>array</code> | $context  | contains details of the unit found |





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
