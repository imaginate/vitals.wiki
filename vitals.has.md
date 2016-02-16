# vitals.has [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [has](#has) | [base][base] |  |
| [has.key](#haskey) | [base][base] |  |
| [has.value](#hasvalue) | [base][base] | has.val |
| [has.pattern](#haspattern) | [base][base] |  |
| [has.substring](#hassubstring) | [base][base] | has.substr |
| [has.enumerable](#hasenumerable) | [base][base] | has.enum |


## has
A shortcut for [Object.prototype.hasOwnProperty](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty) (that accepts `null`), [String.prototype.includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes), [RegExp.prototype.test](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test), and [Array.prototype.includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes).

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.js)

**Params**<br>
  1. **source**  <i>` ?(Object|function|string|Array) `</i>
  2. **key**  <i>` * `</i>

    Details (per source type):
      - string: For a RegExp key the source is tested for the RegExp pattern. Otherwise the source is searched for a substring of the string-converted key.
      - array/arguments: The key is searched for in the source's indexed values.


**Returns**
<i>boolean</i>


## has.key
A shortcut for [Object.prototype.hasOwnProperty](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty) that accepts `null`.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.key.js)

**Params**<br>
  1. **source**  <i>` ?(Object|function) `</i>
  2. **key**  <i>` * `</i>


**Returns**
<i>boolean</i>


## has.value
A shortcut that checks for a value in an object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.value.js)

**Params**<br>
  1. **source**  <i>` ?(Object|function) `</i>
  2. **val**  <i>` * `</i>


**Returns**
<i>boolean</i>


## has.pattern
A shortcut for [String.prototype.includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes) and [RegExp.prototype.test](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test).

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.pattern.js)

**Params**<br>
  1. **source**  <i>` string `</i>
  2. **pattern**  <i>` * `</i>


**Returns**
<i>boolean</i>


## has.substring
A shortcut for [String.prototype.includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes).

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.substring.js)

**Params**<br>
  1. **source**  <i>` string `</i>
  2. **str**  <i>` * `</i>


**Returns**
<i>boolean</i>


## has.enumerable
A shortcut for [Object.prototype.propertyIsEnumerable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/propertyIsEnumerable) that accepts `null`.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/has/has.enumerable.js)

**Params**<br>
  1. **source**  <i>` ?(Object|function) `</i>
  2. **key**  <i>` * `</i>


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