# [PubDB](../home.md)

# Class: \PlgSearchPubdb
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Content search plugin.

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public onContentSearchAreas()](../classes/PlgSearchPubdb.md#method_onContentSearchAreas)
* [public onContentSearch()](../classes/PlgSearchPubdb.md#method_onContentSearch)
---
### Details
* File: [plugins/search/pubdb/pubdb.php](../files/plugins.search.pubdb.pubdb.md)
* Package: Joomla.Plugin\Search.content
* Class Hierarchy: 
  * [\Joomla\CMS\Plugin\CMSPlugin]()
  * \PlgSearchPubdb
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

---
## Methods
<a name="method_onContentSearchAreas" class="anchor"></a>
#### public onContentSearchAreas() : array

```
public onContentSearchAreas() : array
```

**Summary**

Determine areas searchable by this plugin.

**Details:**
* Inherited From: [\PlgSearchPubdb](../classes/PlgSearchPubdb.md)

**Returns:** array - An array of search areas.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_onContentSearch" class="anchor"></a>
#### public onContentSearch() : array

```
public onContentSearch(string  $text, string  $phrase = &#039;&#039;, string  $ordering = &#039;&#039;, mixed  $areas = null) : array
```

**Summary**

Search content (articles).

**Description**

The SQL must return the following fields that are used in a common display
routine: href, title, section, created, text, browsernav.

**Details:**
* Inherited From: [\PlgSearchPubdb](../classes/PlgSearchPubdb.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $text  | Target search string. |
| <code>string</code> | $phrase  | Matching option (possible values: exact|any|all).  Default is "any". |
| <code>string</code> | $ordering  | Ordering option (possible values: newest|oldest|popular|alpha|category).  Default is "newest". |
| <code>mixed</code> | $areas  | An array if the search it to be restricted to areas or null to search all areas. |

**Returns:** array - Search results.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |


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
