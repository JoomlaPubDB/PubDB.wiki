**Summary:**

Publicationlists list Pubdbcontroller class.

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public getModel()](#method_getModel)
* [public export()](#method_export)
---
### Details
* File: [publicationlists.php](../files/publicationlists.md)
* Package: Com_Pubdb
* Class Hierarchy: 
  * [\PubdbController]()
  * \PubdbControllerPublicationlists
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

---
## Methods
<a name="method_getModel" class="anchor"></a>
#### public getModel() : object

```
public getModel(string  $name = &#039;Publicationlists&#039;, string  $prefix = &#039;PubdbModel&#039;, array  $config = array()) : object
```

**Summary**

Proxy for getModel.

**Details:**
* Inherited From: [\PubdbControllerPublicationlists]()
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | The model name. Optional. |
| <code>string</code> | $prefix  | The class prefix. Optional |
| <code>array</code> | $config  | Configuration array for model. Optional |

**Returns:** object - The model

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 1.6 |  |

<a name="method_export" class="anchor"></a>
#### public export() 

```
public export() 
```

**Summary**

Export Task to enable downloading a BibTex file in the publication list site.

**Details:**
* Inherited From: [\PubdbControllerPublicationlists]()
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |



##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since |  | v0.0.7 |
