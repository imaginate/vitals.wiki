# vitals.is Data Types [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)
- [Data Types](#data-types)
  - [General](#type-general)
  - [Arrays](#type-arrays)
  - [Hash Maps](#type-maps)
- [Alias Options](#alias-options)
  - [General](#alias-general)
  - [Arrays](#alias-arrays)
  - [Hash Maps](#alias-maps)
- [Special Characters](#special-characters)


## Data Types

<a name="type-general"></a>
### General

| Primitives    | JS Objects    | DOM Objects  | Others    |
| :------------ | :------------ | :----------- | :-------- |
| `"null"`      | `"object"`    | `"element"`  | `"empty"` |
| `"undefined"` | `"function"`  | `"document"` |           |
| `"boolean"`   | `"regexp"`    |              |           |
| `"string"`    | `"array"`     |              |           |
| `"number"`    | `"date"`      |              |           |
| `"nan"`       | `"error"`     |              |           |
|               | `"arguments"` |              |           |

<a name="type-arrays"></a>
### Arrays

| Primitives   | JS Objects    | DOM Objects   |
| :----------- | :------------ | :------------ |
| `"nulls"`    | `"objects"`   | `"elements"`  |
| `"booleans"` | `"functions"` | `"documents"` |
| `"strings"`  | `"regexps"`   |               |
| `"numbers"`  | `"arrays"`    |               |
| `"nans"`     | `"dates"`     |               |
|              | `"errors"`    |               |

<a name="type-maps"></a>
### Hash Maps

| Primitives     | JS Objects      | DOM Objects     |
| :------------- | :-------------- | :-------------- |
| `"nullMap"`    | `"objectMap"`   | `"elementMap"`  |
| `"booleanMap"` | `"functionMap"` | `"documentMap"` |
| `"stringMap"`  | `"regexpMap"`   |                 |
| `"numberMap"`  | `"arrayMap"`    |                 |
| `"nanMap"`     | `"dateMap"`     |                 |
|                | `"errorMap"`    |                 |


## Alias Options

<a name="alias-general"></a>
### General

| Alias     | Type          |
| :-------- | :------------ |
| `"nil"`   | `"null"`      |
| `"str"`   | `"string"`    |
| `"num"`   | `"number"`    |
| `"bool"`  | `"boolean"`   |
| `"obj"`   | `"object"`    |
| `"fn"`    | `"function"`  |
| `"func"`  | `"function"`  |
| `"re"`    | `"regexp"`    |
| `"regex"` | `"regexp"`    |
| `"arr"`   | `"array"`     |
| `"err"`   | `"error"`     |
| `"args"`  | `"arguments"` |
| `"elem"`  | `"element"`   |
| `"doc"`   | `"document"`  |
| `"any"`   | `"*"`         |

<a name="alias-arrays"></a>
### Arrays

| Alias      | Type          |
| :--------- | :------------ |
| `"nils"`   | `"nulls"`     |
| `"strs"`   | `"strings"`   |
| `"nums"`   | `"numbers"`   |
| `"bools"`  | `"booleans"`  |
| `"objs"`   | `"objects"`   |
| `"fns"`    | `"functions"` |
| `"funcs"`  | `"functions"` |
| `"res"`    | `"regexps"`   |
| `"regexs"` | `"regexps"`   |
| `"arrs"`   | `"arrays"`    |
| `"errs"`   | `"errors"`    |
| `"elems"`  | `"elements"`  |
| `"docs"`   | `"documents"` |

<a name="alias-maps"></a>
### Hash Maps

| Alias        | Type            |
| :----------- | :-------------- |
| `"nilMap"`   | `"nullMap"`     |
| `"strMap"`   | `"stringMap"`   |
| `"numMap"`   | `"numberMap"`   |
| `"boolMap"`  | `"booleanMap"`  |
| `"objMap"`   | `"objectMap"`   |
| `"fnMap"`    | `"functionMap"` |
| `"funcMap"`  | `"functionMap"` |
| `"reMap"`    | `"regexpMap"`   |
| `"regexMap"` | `"regexpMap"`   |
| `"arrMap"`   | `"arrayMap"`    |
| `"errMap"`   | `"errorMap"`    |
| `"elemMap"`  | `"elementMap"`  |
| `"docMap"`   | `"documentMap"` |


## Special Characters

| Char  | Details                                  | Example           |
| :---- | :--------------------------------------- | :---------------- |
| `"*"` | value can be any type                    | `"*"`             |
| `"|"` | separates multiple type options          | `"string|number"` |
| `"!"` | marks objects as non-nullable            | `"!stringMap"`    |
| `"?"` | marks primitives & functions as nullable | `"?string"`       |
| `"="` | value may be undefined                   | `"string|array="` |


--
**Happy Developing,**

<a href="http://www.algorithmiv.com/vitals"><img src="http://www.algorithmiv.com/images/aIV-logo.png" alt="Algorithm IV Logo" /></a>
