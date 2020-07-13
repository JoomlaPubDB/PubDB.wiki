# [PubDB](../home.md)

# Class: \RenanBr\BibTexParser\Parser
### Namespace: [\RenanBr\BibTexParser](../namespaces/RenanBr.BibTexParser.md)
---
---
### Constants
* [ TYPE](../classes/RenanBr.BibTexParser.Parser.md#constant_TYPE)
* [ CITATION_KEY](../classes/RenanBr.BibTexParser.Parser.md#constant_CITATION_KEY)
* [ TAG_NAME](../classes/RenanBr.BibTexParser.Parser.md#constant_TAG_NAME)
* [ RAW_TAG_CONTENT](../classes/RenanBr.BibTexParser.Parser.md#constant_RAW_TAG_CONTENT)
* [ BRACED_TAG_CONTENT](../classes/RenanBr.BibTexParser.Parser.md#constant_BRACED_TAG_CONTENT)
* [ QUOTED_TAG_CONTENT](../classes/RenanBr.BibTexParser.Parser.md#constant_QUOTED_TAG_CONTENT)
* [ ENTRY](../classes/RenanBr.BibTexParser.Parser.md#constant_ENTRY)
* [ NONE](../classes/RenanBr.BibTexParser.Parser.md#constant_NONE)
* [ COMMENT](../classes/RenanBr.BibTexParser.Parser.md#constant_COMMENT)
* [ FIRST_TAG_NAME](../classes/RenanBr.BibTexParser.Parser.md#constant_FIRST_TAG_NAME)
* [ POST_TYPE](../classes/RenanBr.BibTexParser.Parser.md#constant_POST_TYPE)
* [ POST_TAG_NAME](../classes/RenanBr.BibTexParser.Parser.md#constant_POST_TAG_NAME)
* [ PRE_TAG_CONTENT](../classes/RenanBr.BibTexParser.Parser.md#constant_PRE_TAG_CONTENT)
---
### Properties
* [private $state](../classes/RenanBr.BibTexParser.Parser.md#property_state)
* [private $buffer](../classes/RenanBr.BibTexParser.Parser.md#property_buffer)
* [private $bufferOffset](../classes/RenanBr.BibTexParser.Parser.md#property_bufferOffset)
* [private $firstTagSnapshot](../classes/RenanBr.BibTexParser.Parser.md#property_firstTagSnapshot)
* [private $originalEntryBuffer](../classes/RenanBr.BibTexParser.Parser.md#property_originalEntryBuffer)
* [private $originalEntryOffset](../classes/RenanBr.BibTexParser.Parser.md#property_originalEntryOffset)
* [private $skipOriginalEntryReading](../classes/RenanBr.BibTexParser.Parser.md#property_skipOriginalEntryReading)
* [private $line](../classes/RenanBr.BibTexParser.Parser.md#property_line)
* [private $column](../classes/RenanBr.BibTexParser.Parser.md#property_column)
* [private $offset](../classes/RenanBr.BibTexParser.Parser.md#property_offset)
* [private $isTagContentEscaped](../classes/RenanBr.BibTexParser.Parser.md#property_isTagContentEscaped)
* [private $mayConcatenateTagContent](../classes/RenanBr.BibTexParser.Parser.md#property_mayConcatenateTagContent)
* [private $tagContentDelimiter](../classes/RenanBr.BibTexParser.Parser.md#property_tagContentDelimiter)
* [private $braceLevel](../classes/RenanBr.BibTexParser.Parser.md#property_braceLevel)
* [private $listeners](../classes/RenanBr.BibTexParser.Parser.md#property_listeners)
---
### Methods
* [public addListener()](../classes/RenanBr.BibTexParser.Parser.md#method_addListener)
* [public parseFile()](../classes/RenanBr.BibTexParser.Parser.md#method_parseFile)
* [public parseString()](../classes/RenanBr.BibTexParser.Parser.md#method_parseString)
* [private parse()](../classes/RenanBr.BibTexParser.Parser.md#method_parse)
* [private reset()](../classes/RenanBr.BibTexParser.Parser.md#method_reset)
* [private read()](../classes/RenanBr.BibTexParser.Parser.md#method_read)
* [private readNone()](../classes/RenanBr.BibTexParser.Parser.md#method_readNone)
* [private readComment()](../classes/RenanBr.BibTexParser.Parser.md#method_readComment)
* [private readType()](../classes/RenanBr.BibTexParser.Parser.md#method_readType)
* [private readPostType()](../classes/RenanBr.BibTexParser.Parser.md#method_readPostType)
* [private readTagName()](../classes/RenanBr.BibTexParser.Parser.md#method_readTagName)
* [private readPostTagName()](../classes/RenanBr.BibTexParser.Parser.md#method_readPostTagName)
* [private readPreTagContent()](../classes/RenanBr.BibTexParser.Parser.md#method_readPreTagContent)
* [private readRawTagContent()](../classes/RenanBr.BibTexParser.Parser.md#method_readRawTagContent)
* [private readDelimitedTagContent()](../classes/RenanBr.BibTexParser.Parser.md#method_readDelimitedTagContent)
* [private readOriginalEntry()](../classes/RenanBr.BibTexParser.Parser.md#method_readOriginalEntry)
* [private triggerListeners()](../classes/RenanBr.BibTexParser.Parser.md#method_triggerListeners)
* [private triggerListenersWithCurrentBuffer()](../classes/RenanBr.BibTexParser.Parser.md#method_triggerListenersWithCurrentBuffer)
* [private triggerListenersWithFirstTagSnapshotAs()](../classes/RenanBr.BibTexParser.Parser.md#method_triggerListenersWithFirstTagSnapshotAs)
* [private appendToBuffer()](../classes/RenanBr.BibTexParser.Parser.md#method_appendToBuffer)
* [private takeBufferSnapshot()](../classes/RenanBr.BibTexParser.Parser.md#method_takeBufferSnapshot)
* [private throwExceptionAccordingToConcatenationAvailability()](../classes/RenanBr.BibTexParser.Parser.md#method_throwExceptionAccordingToConcatenationAvailability)
* [private throwExceptionIfBufferIsEmpty()](../classes/RenanBr.BibTexParser.Parser.md#method_throwExceptionIfBufferIsEmpty)
* [private throwExceptionIfReadingEntry()](../classes/RenanBr.BibTexParser.Parser.md#method_throwExceptionIfReadingEntry)
* [private isEntryState()](../classes/RenanBr.BibTexParser.Parser.md#method_isEntryState)
* [private isWhitespace()](../classes/RenanBr.BibTexParser.Parser.md#method_isWhitespace)
---
### Details
* File: [administrator/helpers/vendor/renanbr/bibtex-parser/src/Parser.php](../files/administrator.helpers.vendor.renanbr.bibtex-parser.src.Parser.md)
* Package: Default
* Class Hierarchy:
  * \RenanBr\BibTexParser\Parser
---
## Constants
<a name="constant_TYPE" class="anchor"></a>
###### TYPE
```
TYPE = 'type'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_CITATION_KEY" class="anchor"></a>
###### CITATION_KEY
```
CITATION_KEY = 'citation_key'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_TAG_NAME" class="anchor"></a>
###### TAG_NAME
```
TAG_NAME = 'tag_name'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_RAW_TAG_CONTENT" class="anchor"></a>
###### RAW_TAG_CONTENT
```
RAW_TAG_CONTENT = 'raw_tag_content'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_BRACED_TAG_CONTENT" class="anchor"></a>
###### BRACED_TAG_CONTENT
```
BRACED_TAG_CONTENT = 'braced_tag_content'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_QUOTED_TAG_CONTENT" class="anchor"></a>
###### QUOTED_TAG_CONTENT
```
QUOTED_TAG_CONTENT = 'quoted_tag_content'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_ENTRY" class="anchor"></a>
###### ENTRY
```
ENTRY = 'entry'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_NONE" class="anchor"></a>
###### NONE
```
NONE = 'none'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_COMMENT" class="anchor"></a>
###### COMMENT
```
COMMENT = 'comment'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_FIRST_TAG_NAME" class="anchor"></a>
###### FIRST_TAG_NAME
```
FIRST_TAG_NAME = 'first_tag_name'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_POST_TYPE" class="anchor"></a>
###### POST_TYPE
```
POST_TYPE = 'post_type'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_POST_TAG_NAME" class="anchor"></a>
###### POST_TAG_NAME
```
POST_TAG_NAME = 'post_tag_name'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_PRE_TAG_CONTENT" class="anchor"></a>
###### PRE_TAG_CONTENT
```
PRE_TAG_CONTENT = 'pre_tag_content'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

---
## Properties
<a name="property_state"></a>
#### private $state : string
---
**Type:** string

**Details:**


<a name="property_buffer"></a>
#### private $buffer : string
---
**Type:** string

**Details:**


<a name="property_bufferOffset"></a>
#### private $bufferOffset : null|integer
---
**Type:** null|integer

**Details:**


<a name="property_firstTagSnapshot"></a>
#### private $firstTagSnapshot : null|array
---
**Type:** null|array

**Details:**


<a name="property_originalEntryBuffer"></a>
#### private $originalEntryBuffer : null|string
---
**Type:** null|string

**Details:**


<a name="property_originalEntryOffset"></a>
#### private $originalEntryOffset : null|integer
---
**Type:** null|integer

**Details:**


<a name="property_skipOriginalEntryReading"></a>
#### private $skipOriginalEntryReading : boolean
---
**Type:** boolean

**Details:**


<a name="property_line"></a>
#### private $line : integer
---
**Type:** integer

**Details:**


<a name="property_column"></a>
#### private $column : integer
---
**Type:** integer

**Details:**


<a name="property_offset"></a>
#### private $offset : integer
---
**Type:** integer

**Details:**


<a name="property_isTagContentEscaped"></a>
#### private $isTagContentEscaped : boolean
---
**Type:** boolean

**Details:**


<a name="property_mayConcatenateTagContent"></a>
#### private $mayConcatenateTagContent : boolean
---
**Type:** boolean

**Details:**


<a name="property_tagContentDelimiter"></a>
#### private $tagContentDelimiter : null|string
---
**Type:** null|string

**Details:**


<a name="property_braceLevel"></a>
#### private $braceLevel : integer
---
**Type:** integer

**Details:**


<a name="property_listeners"></a>
#### private $listeners : array&lt;mixed,\RenanBr\BibTexParser\ListenerInterface&gt;
---
**Type:** array&lt;mixed,<a href="../classes/RenanBr.BibTexParser.ListenerInterface.html">\RenanBr\BibTexParser\ListenerInterface</a>&gt;

**Details:**



---
## Methods
<a name="method_addListener" class="anchor"></a>
#### public addListener() 

```
public addListener(\RenanBr\BibTexParser\ListenerInterface  $listener) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code><a href="../classes/RenanBr.BibTexParser.ListenerInterface.html">\RenanBr\BibTexParser\ListenerInterface</a></code> | $listener  |  |




<a name="method_parseFile" class="anchor"></a>
#### public parseFile() 

```
public parseFile(string  $file) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $file  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \RenanBr\BibTexParser\Exception\ParserException | if $file given is not a valid BibTeX |
| \ErrorException | if $file given is not readable |




<a name="method_parseString" class="anchor"></a>
#### public parseString() 

```
public parseString(string  $string) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $string  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \RenanBr\BibTexParser\Exception\ParserException | if $string given is not a valid BibTeX |




<a name="method_parse" class="anchor"></a>
#### private parse() 

```
private parse(string  $text) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $text  |  |




<a name="method_reset" class="anchor"></a>
#### private reset() 

```
private reset() 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)




<a name="method_read" class="anchor"></a>
#### private read() 

```
private read(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readNone" class="anchor"></a>
#### private readNone() 

```
private readNone(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readComment" class="anchor"></a>
#### private readComment() 

```
private readComment(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readType" class="anchor"></a>
#### private readType() 

```
private readType(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readPostType" class="anchor"></a>
#### private readPostType() 

```
private readPostType(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readTagName" class="anchor"></a>
#### private readTagName() 

```
private readTagName(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readPostTagName" class="anchor"></a>
#### private readPostTagName() 

```
private readPostTagName(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readPreTagContent" class="anchor"></a>
#### private readPreTagContent() 

```
private readPreTagContent(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readRawTagContent" class="anchor"></a>
#### private readRawTagContent() 

```
private readRawTagContent(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readDelimitedTagContent" class="anchor"></a>
#### private readDelimitedTagContent() 

```
private readDelimitedTagContent(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_readOriginalEntry" class="anchor"></a>
#### private readOriginalEntry() 

```
private readOriginalEntry(string  $char, string  $previousState) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |
| <code>string</code> | $previousState  |  |




<a name="method_triggerListeners" class="anchor"></a>
#### private triggerListeners() 

```
private triggerListeners(string  $text, string  $type, array  $context) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $text  |  |
| <code>string</code> | $type  |  |
| <code>array</code> | $context  |  |




<a name="method_triggerListenersWithCurrentBuffer" class="anchor"></a>
#### private triggerListenersWithCurrentBuffer() 

```
private triggerListenersWithCurrentBuffer() 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)




<a name="method_triggerListenersWithFirstTagSnapshotAs" class="anchor"></a>
#### private triggerListenersWithFirstTagSnapshotAs() 

```
private triggerListenersWithFirstTagSnapshotAs(string  $type) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $type  |  |




<a name="method_appendToBuffer" class="anchor"></a>
#### private appendToBuffer() 

```
private appendToBuffer(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_takeBufferSnapshot" class="anchor"></a>
#### private takeBufferSnapshot() : array

```
private takeBufferSnapshot() : array
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)

**Returns:** array


<a name="method_throwExceptionAccordingToConcatenationAvailability" class="anchor"></a>
#### private throwExceptionAccordingToConcatenationAvailability() 

```
private throwExceptionAccordingToConcatenationAvailability(string  $char, boolean  $availability) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |
| <code>boolean</code> | $availability  |  |




<a name="method_throwExceptionIfBufferIsEmpty" class="anchor"></a>
#### private throwExceptionIfBufferIsEmpty() 

```
private throwExceptionIfBufferIsEmpty(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_throwExceptionIfReadingEntry" class="anchor"></a>
#### private throwExceptionIfReadingEntry() 

```
private throwExceptionIfReadingEntry(string  $char) 
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |




<a name="method_isEntryState" class="anchor"></a>
#### private isEntryState() : boolean

```
private isEntryState(string  $state) : boolean
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $state  |  |

**Returns:** boolean


<a name="method_isWhitespace" class="anchor"></a>
#### private isWhitespace() : boolean

```
private isWhitespace(string  $char) : boolean
```

**Details:**
* Inherited From: [\RenanBr\BibTexParser\Parser](../classes/RenanBr.BibTexParser.Parser.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $char  |  |

**Returns:** boolean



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
