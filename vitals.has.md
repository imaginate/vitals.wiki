# vitals.has [![npm version](https://img.shields.io/badge/npm-4.1.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [has](#has) | [base][base] |  |
| [has.key](#haskey) | [base][base] |  |
| [has.value](#hasvalue) | [base][base] | has.val |
| [has.pattern](#haspattern) | [base][base] |  |
| [has.substring](#hassubstring) | [base][base] | has.substr |
| [has.enumerable](#hasenumerable) | [base][base] | has.enum |


## has
Checks if an object owns a property, if an array has a value, or a string has a pattern or substring.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.js)

**Params**<br>
  1. **source**  <i>` ?(Object|function|string|Array) `</i>
  2. **val**  <i>` * `</i>

    Details (per source type):
      - object: The val is converted to a string, and the object is checked for a matching key via [Object.prototype.hasOwnProperty](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty).
      - array: The array is checked for a matching indexed value via `val === value`.
      - string: If a `RegExp` val is provided the string source is tested for a matching pattern via [RegExp.prototype.test](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test). Otherwise the val is converted to a string, and the source string is checked for a matching substring via [String.prototype.includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes) or [String.prototype.indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf).
      - null: Regardless of val `false` is returned.


**Returns**
<i>boolean</i>


## has.key
Checks if an object owns a property.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.key.js)

**Params**<br>
  1. **source**  <i>` (Object|?function) `</i>
  2. **key**  <i>` * `</i>

    Details (per source type):
      - object: The key is converted to a string, and the object is checked for a matching key via [Object.prototype.hasOwnProperty](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty).
      - null: Regardless of key `false` is returned.


**Returns**
<i>boolean</i>


## has.value
Checks if an object or array has a value.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.value.js)

**Params**<br>
  1. **source**  <i>` (Object|?function) `</i>
  2. **val**  <i>` * `</i>

    Details (per source type):
      - object: The object is checked for a matching val via `val === value`.
      - array: The array is checked for a matching indexed value via `val === value`.
      - null: Regardless of val `false` is returned.


**Returns**
<i>boolean</i>


## has.pattern
Checks if a string has a pattern or substring.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.pattern.js)

**Params**<br>
  1. **source**  <i>` string `</i>
  2. **pattern**  <i>` * `</i>

    Details (per pattern type):
      - regex: The string source is tested for a matching pattern via [RegExp.prototype.test](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test).
      - non-regex: The pattern is converted to a string, and the source string is checked for a matching substring via [String.prototype.includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes) or [String.prototype.indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf).


**Returns**
<i>boolean</i>


## has.substring
Checks if a string has a substring.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.substring.js)

**Params**<br>
  1. **source**  <i>` string `</i>
  2. **val**  <i>` * `</i>

    The val is converted to a string, and the source string is checked for a matching substring via [String.prototype.includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes) or [String.prototype.indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf).


**Returns**
<i>boolean</i>


## has.enumerable
Checks if an enumerable property exists in an object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.enumerable.js)

**Params**<br>
  1. **source**  <i>` (Object|?function) `</i>
  2. **key**  <i>` * `</i>

    Details (per source type):
      - object: The key is converted to a string, and the object is checked for a matching key via [Object.prototype.propertyIsEnumerable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/propertyIsEnumerable).
      - null: Regardless of key `false` is returned.


**Returns**
<i>boolean</i>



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