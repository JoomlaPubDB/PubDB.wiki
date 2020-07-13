# [PubDB](../home.md)

# Class: \JFormFieldForeignKey
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Supports a value from an external table

---
### Constants
* No constants found
---
### Properties
* [protected $type](../classes/JFormFieldForeignKey.md#property_type)
* [private $input_type](../classes/JFormFieldForeignKey.md#property_input_type)
* [private $table](../classes/JFormFieldForeignKey.md#property_table)
* [private $key_field](../classes/JFormFieldForeignKey.md#property_key_field)
* [private $value_field](../classes/JFormFieldForeignKey.md#property_value_field)
---
### Methods
* [public getAttribute()](../classes/JFormFieldForeignKey.md#method_getAttribute)
* [protected getInput()](../classes/JFormFieldForeignKey.md#method_getInput)
---
### Details
* File: [administrator/models/fields/foreignkey.php](../files/administrator.models.fields.foreignkey.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\Joomla\CMS\Form\FormField]()
  * \JFormFieldForeignKey
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |
---
## Properties
<a name="property_type"></a>
#### protected $type : string
---
**Summary**

The form field type.

**Type:** string

**Details:**

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="property_input_type"></a>
#### private $input_type : 
---
**Type:** 

**Details:**


<a name="property_table"></a>
#### private $table : 
---
**Type:** 

**Details:**


<a name="property_key_field"></a>
#### private $key_field : 
---
**Type:** 

**Details:**


<a name="property_value_field"></a>
#### private $value_field : 
---
**Type:** 

**Details:**



---
## Methods
<a name="method_getAttribute" class="anchor"></a>
#### public getAttribute() : mixed

```
public getAttribute(string  $attr_name, mixed  $default = null) : mixed
```

**Summary**

Wrapper method for getting attributes from the form element

**Details:**
* Inherited From: [\JFormFieldForeignKey](../classes/JFormFieldForeignKey.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $attr_name  | Attribute name |
| <code>mixed</code> | $default  | Optional value to return if attribute not found |

**Returns:** mixed - The value of the attribute if it exists, null otherwise


<a name="method_getInput" class="anchor"></a>
#### protected getInput() : string

```
protected getInput() : string
```

**Summary**

Method to get the field input markup.

**Details:**
* Inherited From: [\JFormFieldForeignKey](../classes/JFormFieldForeignKey.md)

**Returns:** string - The field input markup.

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
