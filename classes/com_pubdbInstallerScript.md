# [PubDB](../home.md)

# Class: \com_pubdbInstallerScript
### Namespace: [\](../namespaces/default.md)
---
**Summary:**

Updates the database structure of the component

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public preflight()](../classes/com_pubdbInstallerScript.md#method_preflight)
* [public install()](../classes/com_pubdbInstallerScript.md#method_install)
* [public update()](../classes/com_pubdbInstallerScript.md#method_update)
* [public uninstall()](../classes/com_pubdbInstallerScript.md#method_uninstall)
* [private installDb()](../classes/com_pubdbInstallerScript.md#method_installDb)
* [private processTable()](../classes/com_pubdbInstallerScript.md#method_processTable)
* [private existsTable()](../classes/com_pubdbInstallerScript.md#method_existsTable)
* [private generateCreateTableStatement()](../classes/com_pubdbInstallerScript.md#method_generateCreateTableStatement)
* [private generateColumnDeclaration()](../classes/com_pubdbInstallerScript.md#method_generateColumnDeclaration)
* [private getFieldType()](../classes/com_pubdbInstallerScript.md#method_getFieldType)
* [private allowsLengthField()](../classes/com_pubdbInstallerScript.md#method_allowsLengthField)
* [private executeFieldsUpdating()](../classes/com_pubdbInstallerScript.md#method_executeFieldsUpdating)
* [private processField()](../classes/com_pubdbInstallerScript.md#method_processField)
* [private addField()](../classes/com_pubdbInstallerScript.md#method_addField)
* [private existsField()](../classes/com_pubdbInstallerScript.md#method_existsField)
* [private needsToUpdate()](../classes/com_pubdbInstallerScript.md#method_needsToUpdate)
* [private generateChangeFieldStatement()](../classes/com_pubdbInstallerScript.md#method_generateChangeFieldStatement)
* [private generateAddFieldStatement()](../classes/com_pubdbInstallerScript.md#method_generateAddFieldStatement)
* [private installPlugins()](../classes/com_pubdbInstallerScript.md#method_installPlugins)
* [private isAlreadyInstalled()](../classes/com_pubdbInstallerScript.md#method_isAlreadyInstalled)
* [private installModules()](../classes/com_pubdbInstallerScript.md#method_installModules)
* [private uninstallPlugins()](../classes/com_pubdbInstallerScript.md#method_uninstallPlugins)
* [private uninstallModules()](../classes/com_pubdbInstallerScript.md#method_uninstallModules)
---
### Details
* File: [script.php](../files/script.md)
* Package: Com_Pubdb
* Class Hierarchy:
  * \com_pubdbInstallerScript
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| version |  | Release: 0.2b |
| author |  | Component Creator <support@component-creator.com> |
| since | 0.1b |  |

---
## Methods
<a name="method_preflight" class="anchor"></a>
#### public preflight() : boolean

```
public preflight(string  $type, mixed  $parent) : boolean
```

**Summary**

Method called before install/update the component. Note: This method won't be called during uninstall process.

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $type  | Type of process [install | update] |
| <code>mixed</code> | $parent  | Object who called this method |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** boolean - True if the process should continue, false otherwise


<a name="method_install" class="anchor"></a>
#### public install() : void

```
public install(mixed  $parent) : void
```

**Summary**

Method to install the component

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $parent  | Object who called this method. |

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.2b |  |

<a name="method_update" class="anchor"></a>
#### public update() : void

```
public update(mixed  $parent) : void
```

**Summary**

Method to update the component

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $parent  | Object who called this method. |

**Returns:** void


<a name="method_uninstall" class="anchor"></a>
#### public uninstall() : void

```
public uninstall(mixed  $parent) : void
```

**Summary**

Method to uninstall the component

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $parent  | Object who called this method. |

**Returns:** void


<a name="method_installDb" class="anchor"></a>
#### private installDb() : void

```
private installDb(mixed  $parent) : void
```

**Summary**

Method to update the DB of the component

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $parent  | Object who started the upgrading process |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \Exception |  |

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.2b |  |

<a name="method_processTable" class="anchor"></a>
#### private processTable() : void

```
private processTable(\JApplicationCms  $app, \SimpleXMLElement  $table) : void
```

**Summary**

Process a table

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>\JApplicationCms</code> | $app  | Application object |
| <code>\SimpleXMLElement</code> | $table  | Table to process |

**Returns:** void

##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| since | 0.2b |  |

<a name="method_existsTable" class="anchor"></a>
#### private existsTable() : boolean

```
private existsTable(string  $table_name) : boolean
```

**Summary**

Checks if a certain exists on the current database

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $table_name  | Name of the table |

**Returns:** boolean - True if it exists, false if it does not.


<a name="method_generateCreateTableStatement" class="anchor"></a>
#### private generateCreateTableStatement() : string

```
private generateCreateTableStatement(\SimpleXMLElement  $table) : string
```

**Summary**

Generates a 'CREATE TABLE' statement for the tables passed by argument.

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>\SimpleXMLElement</code> | $table  | Table of the database |

**Returns:** string - 'CREATE TABLE' statement


<a name="method_generateColumnDeclaration" class="anchor"></a>
#### private generateColumnDeclaration() : string

```
private generateColumnDeclaration(\SimpleXMLElement  $field) : string
```

**Summary**

Generate a column declaration

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>\SimpleXMLElement</code> | $field  | Field data |

**Returns:** string - Column declaration


<a name="method_getFieldType" class="anchor"></a>
#### private getFieldType() : mixed

```
private getFieldType(\SimpleXMLElement  $field) : mixed
```

**Summary**

Generates SQL field type of a field.

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>\SimpleXMLElement</code> | $field  | Field information |

**Returns:** mixed - SQL string data type, false on failure.


<a name="method_allowsLengthField" class="anchor"></a>
#### private allowsLengthField() : boolean

```
private allowsLengthField(string  $field_type) : boolean
```

**Summary**

Check if a SQL type allows length values.

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $field_type  | SQL type |

**Returns:** boolean - True if it allows length values, false if it does not.


<a name="method_executeFieldsUpdating" class="anchor"></a>
#### private executeFieldsUpdating() : void

```
private executeFieldsUpdating(\JApplicationCms  $app, \SimpleXMLElement  $table) : void
```

**Summary**

Updates all the fields related to a table.

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>\JApplicationCms</code> | $app  | Application Object |
| <code>\SimpleXMLElement</code> | $table  | Table information. |

**Returns:** void


<a name="method_processField" class="anchor"></a>
#### private processField() : void

```
private processField(\JApplicationCms  $app, string  $table_name, \SimpleXMLElement  $field) : void
```

**Summary**

Process a certain field.

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>\JApplicationCms</code> | $app  | Application object |
| <code>string</code> | $table_name  | The name of the table that contains the field. |
| <code>\SimpleXMLElement</code> | $field  | Field Information. |

**Returns:** void


<a name="method_addField" class="anchor"></a>
#### private addField() : mixed

```
private addField(string  $table_name, \SimpleXMLElement  $field) : mixed
```

**Summary**

Add a field if it does not exists or modify it if it does.

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $table_name  | Table name |
| <code>\SimpleXMLElement</code> | $field  | Field Information |

**Returns:** mixed - Constant on success(self::$MODIFIED | self::$NOT_MODIFIED), error message if an error occurred


<a name="method_existsField" class="anchor"></a>
#### private existsField() : boolean

```
private existsField(string  $table_name, string  $field_name) : boolean
```

**Summary**

Checks if a field exists on a table

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $table_name  | Table name |
| <code>string</code> | $field_name  | Field name |

**Returns:** boolean - True if exists, false if it do


<a name="method_needsToUpdate" class="anchor"></a>
#### private needsToUpdate() : boolean

```
private needsToUpdate(string  $table_name, \SimpleXMLElement  $field) : boolean
```

**Summary**

Check if a field needs to be updated.

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $table_name  | Table name |
| <code>\SimpleXMLElement</code> | $field  | Field information |

**Returns:** boolean - True if the field has to be updated, false otherwise


<a name="method_generateChangeFieldStatement" class="anchor"></a>
#### private generateChangeFieldStatement() : string

```
private generateChangeFieldStatement(string  $table_name, \SimpleXMLElement  $field) : string
```

**Summary**

Generates an change column statement

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $table_name  | Table name |
| <code>\SimpleXMLElement</code> | $field  | Field Information |

**Returns:** string - Change column statement


<a name="method_generateAddFieldStatement" class="anchor"></a>
#### private generateAddFieldStatement() : string

```
private generateAddFieldStatement(string  $table_name, \SimpleXMLElement  $field) : string
```

**Summary**

Generates an add column statement

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $table_name  | Table name |
| <code>\SimpleXMLElement</code> | $field  | Field Information |

**Returns:** string - Add column statement


<a name="method_installPlugins" class="anchor"></a>
#### private installPlugins() : void

```
private installPlugins(mixed  $parent) : void
```

**Summary**

Installs plugins for this component

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $parent  | Object who called the install/update method |

**Returns:** void


<a name="method_isAlreadyInstalled" class="anchor"></a>
#### private isAlreadyInstalled() : boolean

```
private isAlreadyInstalled(string  $type, string  $name, mixed  $folder = null) : boolean
```

**Summary**

Check if an extension is already installed in the system

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $type  | Extension type |
| <code>string</code> | $name  | Extension name |
| <code>mixed</code> | $folder  | Extension folder(for plugins) |

**Returns:** boolean


<a name="method_installModules" class="anchor"></a>
#### private installModules() : void

```
private installModules(mixed  $parent) : void
```

**Summary**

Installs plugins for this component

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $parent  | Object who called the install/update method |

**Returns:** void


<a name="method_uninstallPlugins" class="anchor"></a>
#### private uninstallPlugins() : void

```
private uninstallPlugins(mixed  $parent) : void
```

**Summary**

Uninstalls plugins

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $parent  | Object who called the uninstall method |

**Returns:** void


<a name="method_uninstallModules" class="anchor"></a>
#### private uninstallModules() : void

```
private uninstallModules(mixed  $parent) : void
```

**Summary**

Uninstalls plugins

**Details:**
* Inherited From: [\com_pubdbInstallerScript](../classes/com_pubdbInstallerScript.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $parent  | Object who called the uninstall method |

**Returns:** void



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
