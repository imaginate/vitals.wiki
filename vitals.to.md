# vitals.to [![npm version](https://img.shields.io/badge/npm-4.1.2-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [to.string](#tostring) | [base][base] | to.str |
| [to.number](#tonumber) | [base][base] | to.num |
| [to.boolean](#toboolean) | [base][base] | to.bool |
| [to.array](#toarray) | [base][base] | to.arr |
| [to.regexp](#toregexp) | [base][base] | to.re, to.regex |
| [to.upperCase](#toupperCase) | [base][base] | to.upper |
| [to.lowerCase](#tolowerCase) | [base][base] | to.lower |
| [to.file](#tofile) | [fs][fs] |  |


## to.string
Converts a value to a string.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/to/to.string.js)

**Params**<br>
  1. **val**  <i>` * `</i>
  2. **joiner**  <i>` string= `</i>

    Only valid if an array val is used.


**Returns**
<i>string</i>


## to.number
Converts a primitive value to a number.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/to/to.number.js)

**Params**<br>
  1. **val**  <i>` ?(string|number|boolean) `</i>

    Only [valid strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number#Convert_numeric_strings_to_numbers) allowed.


**Returns**
<i>number</i>

`NaN` values will not be returned.


## to.boolean
Converts a value to a boolean.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/to/to.boolean.js)

**Params**<br>
  1. **val**  <i>` * `</i>


**Returns**
<i>boolean</i>


## to.array
Converts a value to an array.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/to/to.array.js)

**Params**<br>
  1. **val**  <i>` (string|number) `</i>

    Details per val type:
      - string: [String.prototype.split](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split) is called on the string.
      - number: A new array of val length is returned.
  2. **separator**  <i>` *= `</i>

    Only used with a string val. If no separator is defined one of the following values is used (values listed in order of rank):
      - `", "`
      - `","`
      - `"|"`
      - `" "`


**Returns**
<i>!Array</i>


## to.regexp
Converts a string to a regex.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/to/to.regexp.js)

**Params**<br>
  1. **source**  <i>` string `</i>
  2. **flags**  <i>` string= `</i>


**Returns**
<i>!RegExp</i>


## to.upperCase
Converts a string to upper case.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/to/to.upperCase.js)

**Params**<br>
  1. **str**  <i>` string `</i>


**Returns**
<i>string</i>


## to.lowerCase
Converts a string to lower case.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/to/to.lowerCase.js)

**Params**<br>
  1. **str**  <i>` string `</i>


**Returns**
<i>string</i>


## to.file
Move the contents of a file to a new or existing file.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/to/to.file.js)

**Params**<br>
  1. **contents**  <i>` (!Buffer|string) `</i>
  2. **filepath**  <i>` string `</i>
  3. **encoding**  <i>` ?string= `</i>

    default value: ` 'utf8' `

     If `null` no encoding is set.


**Returns**
<i>(!Buffer|string)</i>

The contents.



--
**Happy Developing,**

<a href="http://www.algorithmiv.com/vitals"><img src="http://www.algorithmiv.com/images/aIV-logo.png" alt="Algorithm IV Logo" /></a>


[base]: https://github.com/imaginate/vitals/wiki#api
[strict]: https://github.com/imaginate/vitals/wiki#api
[fs]: https://github.com/imaginate/vitals/wiki#api
[shell]: https://github.com/imaginate/vitals/wiki#api
[amend]: https://github.com/imaginate/vitals/wiki/vitals.amend
[copy]: https://github.com/imaginate/vitals/wiki/vitals.copy
[create]: https://github.com/imaginate/vitals/wiki/vitals.create
[cut]: https://github.com/imaginate/vitals/wiki/vitals.cut
[each]: https://github.com/imaginate/vitals/wiki/vitals.each
[fill]: https://github.com/imaginate/vitals/wiki/vitals.fill
[freeze]: https://github.com/imaginate/vitals/wiki/vitals.freeze
[fuse]: https://github.com/imaginate/vitals/wiki/vitals.fuse
[get]: https://github.com/imaginate/vitals/wiki/vitals.get
[has]: https://github.com/imaginate/vitals/wiki/vitals.has
[is]: https://github.com/imaginate/vitals/wiki/vitals.is
[remap]: https://github.com/imaginate/vitals/wiki/vitals.remap
[roll]: https://github.com/imaginate/vitals/wiki/vitals.roll
[run]: https://github.com/imaginate/vitals/wiki/vitals.run
[same]: https://github.com/imaginate/vitals/wiki/vitals.same
[seal]: https://github.com/imaginate/vitals/wiki/vitals.seal
[slice]: https://github.com/imaginate/vitals/wiki/vitals.slice
[to]: https://github.com/imaginate/vitals/wiki/vitals.to
[trim]: https://github.com/imaginate/vitals/wiki/vitals.trim
[until]: https://github.com/imaginate/vitals/wiki/vitals.until