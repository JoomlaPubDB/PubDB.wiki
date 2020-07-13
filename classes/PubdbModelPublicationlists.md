# [PubDB](../home.md)

# Class: \PubdbModelPublicationlists
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Methods supporting a list of Pubdb records.

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public __construct()](../classes/PubdbModelPublicationlists.md#method___construct)
* [public getItems()](../classes/PubdbModelPublicationlists.md#method_getItems)
* [protected populateState()](../classes/PubdbModelPublicationlists.md#method_populateState)
* [protected getListQuery()](../classes/PubdbModelPublicationlists.md#method_getListQuery)
* [protected loadFormData()](../classes/PubdbModelPublicationlists.md#method_loadFormData)
* [private getResultFromParams()](../classes/PubdbModelPublicationlists.md#method_getResultFromParams)
* [private getAuthorsFromItem()](../classes/PubdbModelPublicationlists.md#method_getAuthorsFromItem)
* [private isValidDate()](../classes/PubdbModelPublicationlists.md#method_isValidDate)
---
### Details
* File: [site/models/publicationlists.php](../files/site.models.publicationlists.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\MVC\Model\ListModel]()
  * \PubdbModelPublicationlists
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
public __construct(array  $config = array()) 
```

**Summary**

Constructor.

**Details:**
* Inherited From: [\PubdbModelPublicationlists](../classes/PubdbModelPublicationlists.md)
* See Also:
 * [\JController]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $config  | An optional associative array of configuration settings. |



##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_getItems" class="anchor"></a>
#### public getItems() : mixed

```
public getItems() : mixed
```

**Summary**

Method to get an array of data items from the database.

**Description**

After all Items are loaded, call Citation function to create an formatted citation String.
If Datatables are enabled also create an Object with all Items, which can be later encoded to JSON.

**Details:**
* Inherited From: [\PubdbModelPublicationlists](../classes/PubdbModelPublicationlists.md)

**Returns:** mixed - An array of data on success, false on failure.

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_populateState" class="anchor"></a>
#### protected populateState() : void

```
protected populateState(string  $ordering = null, string  $direction = null) : void
```

**Summary**

Method to auto-populate the model state.

**Description**

Note. Calling getState in this method will result in recursion.

**Details:**
* Inherited From: [\PubdbModelPublicationlists](../classes/PubdbModelPublicationlists.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $ordering  | Elements order |
| <code>string</code> | $direction  | Order direction |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_getListQuery" class="anchor"></a>
#### protected getListQuery() : \JDatabaseQuery

```
protected getListQuery() : \JDatabaseQuery
```

**Summary**

Build an SQL query to load the list data.

**Details:**
* Inherited From: [\PubdbModelPublicationlists](../classes/PubdbModelPublicationlists.md)

**Returns:** \JDatabaseQuery

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_loadFormData" class="anchor"></a>
#### protected loadFormData() : void

```
protected loadFormData() : void
```

**Summary**

Overrides the default function to check Date fields format, identified by
"_dateformat" suffix, and erases the field if it's not correct.

**Details:**
* Inherited From: [\PubdbModelPublicationlists](../classes/PubdbModelPublicationlists.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_getResultFromParams" class="anchor"></a>
#### private getResultFromParams() : mixed

```
private getResultFromParams(  $menu_item) : mixed
```

**Summary**

Query database with Back End menu settings to get a pre filtering
Combine all filter settings with AND, the value is a comma separated list use the IN SQL function to query.

**Details:**
* Inherited From: [\PubdbModelPublicationlists](../classes/PubdbModelPublicationlists.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $menu_item  |  |

**Returns:** mixed

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_getAuthorsFromItem" class="anchor"></a>
#### private getAuthorsFromItem() : array

```
private getAuthorsFromItem(  $item) : array
```

**Summary**

Split the last names (comma separated list) of the items to get the amount of authors.

**Description**

Also split the first names and loop through the list to join the last and fist name of the author to a String.

**Details:**
* Inherited From: [\PubdbModelPublicationlists](../classes/PubdbModelPublicationlists.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $item  | item to get names from |

**Returns:** array - array with all author names

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |

<a name="method_isValidDate" class="anchor"></a>
#### private isValidDate() : boolean

```
private isValidDate(string  $date) : boolean
```

**Summary**

Checks if a given date is valid and in a specified format (YYYY-MM-DD)

**Details:**
* Inherited From: [\PubdbModelPublicationlists](../classes/PubdbModelPublicationlists.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $date  | Date to be checked |

**Returns:** boolean

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |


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
