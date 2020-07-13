# [PubDB](../home.md)

# Class: \RenanBr\BibTexParser\Listener
### Namespace: [\RenanBr\BibTexParser](../namespaces/RenanBr.BibTexParser.md)
---
---
### Constants
* No constants found
---
### Properties
* [private $entries](../classes/RenanBr.BibTexParser.Listener.md#property_entries)
* [private $currentTagName](../classes/RenanBr.BibTexParser.Listener.md#property_currentTagName)
* [private $processors](../classes/RenanBr.BibTexParser.Listener.md#property_processors)
* [private $processed](../classes/RenanBr.BibTexParser.Listener.md#property_processed)
---
### Methods
* [public export()](../classes/RenanBr.BibTexParser.Listener.md#method_export)
* [public addProcessor()](../classes/RenanBr.BibTexParser.Listener.md#method_addProcessor)
* [public bibTexUnitFound()](../classes/RenanBr.BibTexParser.Listener.md#method_bibTexUnitFound)
---
### Details
* File: [administrator/helpers/vendor/renanbr/bibtex-parser/src/Listener.php](../files/administrator.helpers.vendor.renanbr.bibtex-parser.src.Listener.md)
* Package: Default
* Class Hierarchy:
  * \RenanBr\BibTexParser\Listener
* Implements:
  * [\RenanBr\BibTexParser\ListenerInterface](../classes/RenanBr.BibTexParser.ListenerInterface.md)
---
## Properties
<a name="property_entries"></a>
#### private $entries : array
---
**Type:** array

**Details:**


<a name="property_currentTagName"></a>
#### private $currentTagName : string
---
**Summary**

Current tag name.

***Description***

Indicates where to save contents when triggered by the parser.

**Type:** string

**Details:**


<a name="property_processors"></a>
#### private $processors : array
---
**Type:** array

**Details:**


<a name="property_processed"></a>
#### private $processed : boolean
---
**Type:** boolean

**Details:**



---
## Methods
<a name="method_export" class="anchor"></a>
#### public export() : array

```
public export() : array
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Listener](../classes/RenanBr.BibTexParser.Listener.md)

**Returns:** array - all entries found during parsing process


<a name="method_addProcessor" class="anchor"></a>
#### public addProcessor() 

```
public addProcessor(callable  $processor) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Listener](../classes/RenanBr.BibTexParser.Listener.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>callable</code> | $processor  | Function to be applied to every BibTeX entry.
                           The processor given must return the modified entry.
                           Processors will be applied in the same order in which they were added.
                           The suggested signature is:
                           function (array $entry): array |




<a name="method_bibTexUnitFound" class="anchor"></a>
#### public bibTexUnitFound() 

```
public bibTexUnitFound(string  $text, string  $type, array  $context) 
```

**Summary**

Called when an unit is found.

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Listener](../classes/RenanBr.BibTexParser.Listener.md)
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
