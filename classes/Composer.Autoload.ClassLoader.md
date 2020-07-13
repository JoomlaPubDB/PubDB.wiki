# [PubDB](../home.md)

# Class: \Composer\Autoload\ClassLoader
### Namespace: [\Composer\Autoload](../namespaces/Composer.Autoload.md)
---
**Summary:**

ClassLoader implements a PSR-0, PSR-4 and classmap class loader.

**Description:**

$loader = new \Composer\Autoload\ClassLoader();

    // register classes with namespaces
    $loader->add('Symfony\Component', __DIR__.'/component');
    $loader->add('Symfony',           __DIR__.'/framework');

    // activate the autoloader
    $loader->register();

    // to enable searching the include path (eg. for PEAR packages)
    $loader->setUseIncludePath(true);

In this example, if you try to use a class in the Symfony\Component
namespace or one of its children (Symfony\Component\Console for instance),
the autoloader will first look for the class under the component/
directory, and it will then fallback to the framework/ directory if not
found before giving up.

This class is loosely based on the Symfony UniversalClassLoader.

---
### Constants
* No constants found
---
### Properties
* [private $prefixLengthsPsr4](../classes/Composer.Autoload.ClassLoader.md#property_prefixLengthsPsr4)
* [private $prefixDirsPsr4](../classes/Composer.Autoload.ClassLoader.md#property_prefixDirsPsr4)
* [private $fallbackDirsPsr4](../classes/Composer.Autoload.ClassLoader.md#property_fallbackDirsPsr4)
* [private $prefixesPsr0](../classes/Composer.Autoload.ClassLoader.md#property_prefixesPsr0)
* [private $fallbackDirsPsr0](../classes/Composer.Autoload.ClassLoader.md#property_fallbackDirsPsr0)
* [private $useIncludePath](../classes/Composer.Autoload.ClassLoader.md#property_useIncludePath)
* [private $classMap](../classes/Composer.Autoload.ClassLoader.md#property_classMap)
* [private $classMapAuthoritative](../classes/Composer.Autoload.ClassLoader.md#property_classMapAuthoritative)
* [private $missingClasses](../classes/Composer.Autoload.ClassLoader.md#property_missingClasses)
* [private $apcuPrefix](../classes/Composer.Autoload.ClassLoader.md#property_apcuPrefix)
---
### Methods
* [public getPrefixes()](../classes/Composer.Autoload.ClassLoader.md#method_getPrefixes)
* [public getPrefixesPsr4()](../classes/Composer.Autoload.ClassLoader.md#method_getPrefixesPsr4)
* [public getFallbackDirs()](../classes/Composer.Autoload.ClassLoader.md#method_getFallbackDirs)
* [public getFallbackDirsPsr4()](../classes/Composer.Autoload.ClassLoader.md#method_getFallbackDirsPsr4)
* [public getClassMap()](../classes/Composer.Autoload.ClassLoader.md#method_getClassMap)
* [public addClassMap()](../classes/Composer.Autoload.ClassLoader.md#method_addClassMap)
* [public add()](../classes/Composer.Autoload.ClassLoader.md#method_add)
* [public addPsr4()](../classes/Composer.Autoload.ClassLoader.md#method_addPsr4)
* [public set()](../classes/Composer.Autoload.ClassLoader.md#method_set)
* [public setPsr4()](../classes/Composer.Autoload.ClassLoader.md#method_setPsr4)
* [public setUseIncludePath()](../classes/Composer.Autoload.ClassLoader.md#method_setUseIncludePath)
* [public getUseIncludePath()](../classes/Composer.Autoload.ClassLoader.md#method_getUseIncludePath)
* [public setClassMapAuthoritative()](../classes/Composer.Autoload.ClassLoader.md#method_setClassMapAuthoritative)
* [public isClassMapAuthoritative()](../classes/Composer.Autoload.ClassLoader.md#method_isClassMapAuthoritative)
* [public setApcuPrefix()](../classes/Composer.Autoload.ClassLoader.md#method_setApcuPrefix)
* [public getApcuPrefix()](../classes/Composer.Autoload.ClassLoader.md#method_getApcuPrefix)
* [public register()](../classes/Composer.Autoload.ClassLoader.md#method_register)
* [public unregister()](../classes/Composer.Autoload.ClassLoader.md#method_unregister)
* [public loadClass()](../classes/Composer.Autoload.ClassLoader.md#method_loadClass)
* [public findFile()](../classes/Composer.Autoload.ClassLoader.md#method_findFile)
* [private findFileWithExtension()](../classes/Composer.Autoload.ClassLoader.md#method_findFileWithExtension)
---
### Details
* File: [administrator/helpers/vendor/composer/ClassLoader.php](../files/administrator.helpers.vendor.composer.ClassLoader.md)
* Package: Default
* Class Hierarchy:
  * \Composer\Autoload\ClassLoader
* See Also:
  * [http://www.php-fig.org/psr/psr-0/](http://www.php-fig.org/psr/psr-0/)
  * [http://www.php-fig.org/psr/psr-4/](http://www.php-fig.org/psr/psr-4/)
---
### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| author |  | Fabien Potencier <fabien@symfony.com> |
| author |  | Jordi Boggiano <j.boggiano@seld.be> |
---
## Properties
<a name="property_prefixLengthsPsr4"></a>
#### private $prefixLengthsPsr4 : 
---
**Type:** 

**Details:**


<a name="property_prefixDirsPsr4"></a>
#### private $prefixDirsPsr4 : 
---
**Type:** 

**Details:**


<a name="property_fallbackDirsPsr4"></a>
#### private $fallbackDirsPsr4 : 
---
**Type:** 

**Details:**


<a name="property_prefixesPsr0"></a>
#### private $prefixesPsr0 : 
---
**Type:** 

**Details:**


<a name="property_fallbackDirsPsr0"></a>
#### private $fallbackDirsPsr0 : 
---
**Type:** 

**Details:**


<a name="property_useIncludePath"></a>
#### private $useIncludePath : 
---
**Type:** 

**Details:**


<a name="property_classMap"></a>
#### private $classMap : 
---
**Type:** 

**Details:**


<a name="property_classMapAuthoritative"></a>
#### private $classMapAuthoritative : 
---
**Type:** 

**Details:**


<a name="property_missingClasses"></a>
#### private $missingClasses : 
---
**Type:** 

**Details:**


<a name="property_apcuPrefix"></a>
#### private $apcuPrefix : 
---
**Type:** 

**Details:**



---
## Methods
<a name="method_getPrefixes" class="anchor"></a>
#### public getPrefixes() 

```
public getPrefixes() 
```

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)




<a name="method_getPrefixesPsr4" class="anchor"></a>
#### public getPrefixesPsr4() 

```
public getPrefixesPsr4() 
```

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)




<a name="method_getFallbackDirs" class="anchor"></a>
#### public getFallbackDirs() 

```
public getFallbackDirs() 
```

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)




<a name="method_getFallbackDirsPsr4" class="anchor"></a>
#### public getFallbackDirsPsr4() 

```
public getFallbackDirsPsr4() 
```

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)




<a name="method_getClassMap" class="anchor"></a>
#### public getClassMap() 

```
public getClassMap() 
```

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)




<a name="method_addClassMap" class="anchor"></a>
#### public addClassMap() 

```
public addClassMap(array  $classMap) 
```

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $classMap  | Class to filename map |




<a name="method_add" class="anchor"></a>
#### public add() 

```
public add(string  $prefix, array&amp;#124;string  $paths, boolean  $prepend = false) 
```

**Summary**

Registers a set of PSR-0 directories for a given prefix, either
appending or prepending to the ones previously set for this prefix.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $prefix  | The prefix |
| <code>array&#124;string</code> | $paths  | The PSR-0 root directories |
| <code>boolean</code> | $prepend  | Whether to prepend the directories |




<a name="method_addPsr4" class="anchor"></a>
#### public addPsr4() 

```
public addPsr4(string  $prefix, array&amp;#124;string  $paths, boolean  $prepend = false) 
```

**Summary**

Registers a set of PSR-4 directories for a given namespace, either
appending or prepending to the ones previously set for this namespace.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $prefix  | The prefix/namespace, with trailing '\\' |
| <code>array&#124;string</code> | $paths  | The PSR-4 base directories |
| <code>boolean</code> | $prepend  | Whether to prepend the directories |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \InvalidArgumentException |  |




<a name="method_set" class="anchor"></a>
#### public set() 

```
public set(string  $prefix, array&amp;#124;string  $paths) 
```

**Summary**

Registers a set of PSR-0 directories for a given prefix,
replacing any others previously set for this prefix.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $prefix  | The prefix |
| <code>array&#124;string</code> | $paths  | The PSR-0 base directories |




<a name="method_setPsr4" class="anchor"></a>
#### public setPsr4() 

```
public setPsr4(string  $prefix, array&amp;#124;string  $paths) 
```

**Summary**

Registers a set of PSR-4 directories for a given namespace,
replacing any others previously set for this namespace.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $prefix  | The prefix/namespace, with trailing '\\' |
| <code>array&#124;string</code> | $paths  | The PSR-4 base directories |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \InvalidArgumentException |  |




<a name="method_setUseIncludePath" class="anchor"></a>
#### public setUseIncludePath() 

```
public setUseIncludePath(boolean  $useIncludePath) 
```

**Summary**

Turns on searching the include path for class files.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>boolean</code> | $useIncludePath  |  |




<a name="method_getUseIncludePath" class="anchor"></a>
#### public getUseIncludePath() : boolean

```
public getUseIncludePath() : boolean
```

**Summary**

Can be used to check if the autoloader uses the include path to check
for classes.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)

**Returns:** boolean


<a name="method_setClassMapAuthoritative" class="anchor"></a>
#### public setClassMapAuthoritative() 

```
public setClassMapAuthoritative(boolean  $classMapAuthoritative) 
```

**Summary**

Turns off searching the prefix and fallback directories for classes
that have not been registered with the class map.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>boolean</code> | $classMapAuthoritative  |  |




<a name="method_isClassMapAuthoritative" class="anchor"></a>
#### public isClassMapAuthoritative() : boolean

```
public isClassMapAuthoritative() : boolean
```

**Summary**

Should class lookup fail if not found in the current class map?

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)

**Returns:** boolean


<a name="method_setApcuPrefix" class="anchor"></a>
#### public setApcuPrefix() 

```
public setApcuPrefix(string&amp;#124;null  $apcuPrefix) 
```

**Summary**

APCu prefix to use to cache found/not-found classes, if the extension is enabled.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string&#124;null</code> | $apcuPrefix  |  |




<a name="method_getApcuPrefix" class="anchor"></a>
#### public getApcuPrefix() : string&amp;#124;null

```
public getApcuPrefix() : string&amp;#124;null
```

**Summary**

The APCu prefix in use, or null if APCu caching is not enabled.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)

**Returns:** string&#124;null


<a name="method_register" class="anchor"></a>
#### public register() 

```
public register(boolean  $prepend = false) 
```

**Summary**

Registers this instance as an autoloader.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>boolean</code> | $prepend  | Whether to prepend the autoloader or not |




<a name="method_unregister" class="anchor"></a>
#### public unregister() 

```
public unregister() 
```

**Summary**

Unregisters this instance as an autoloader.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)




<a name="method_loadClass" class="anchor"></a>
#### public loadClass() : boolean&amp;#124;null

```
public loadClass(string  $class) : boolean&amp;#124;null
```

**Summary**

Loads the given class or interface.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $class  | The name of the class |

**Returns:** boolean&#124;null - True if loaded, null otherwise


<a name="method_findFile" class="anchor"></a>
#### public findFile() : string&amp;#124;false

```
public findFile(string  $class) : string&amp;#124;false
```

**Summary**

Finds the path to the file where the class is defined.

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $class  | The name of the class |

**Returns:** string&#124;false - The path if found, false otherwise


<a name="method_findFileWithExtension" class="anchor"></a>
#### private findFileWithExtension() 

```
private findFileWithExtension(  $class,   $ext) 
```

**Details:**
* Inherited From: [\Composer\Autoload\ClassLoader](../classes/Composer.Autoload.ClassLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $class  |  |
| <code></code> | $ext  |  |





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
