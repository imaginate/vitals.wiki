# vitals.remap [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [remap](#remap) | [base][base] |  |
| [remap.object](#remapobject) | [base][base] | remap.obj |
| [remap.array](#remaparray) | [base][base] | remap.arr |
| [remap.string](#remapstring) | [base][base] | remap.str |


## remap
A shortcut for making a new object/array/string by invoking an action over the values of an existing object/array/string.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/remap/remap.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array|string) `</i>
  2. **iteratee**  <i>` * `</i>

    Details per source type:
      - object: The iteratee must be a function with the optional params - value, key, source. Note this method lazily clones the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
      - array: The iteratee must be a function with the optional params - value, index, source. Note this method lazily slices the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
      - string: The iteratee must be a pattern to search for within the source. If the pattern is not a string or RegExp it will be converted to a string.
  3. **replacement**  <i>` *= `</i>

    Only use (and required) with string sources. If not a string or function the replacement is converted to a string. For details about using replacement functions see the [String.prototype.replace function param](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace#Specifying_a_function_as_a_parameter).
  4. **thisArg**  <i>` Object= `</i>

    If thisArg is supplied the iteratee or replacement function is bound to its value.


**Returns**
<i>!(Object|function|Array|string)</i>


## remap.object
A shortcut for making a new object with the same keys and new values by invoking an action over the values of an existing object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/remap/remap.object.js)

**Params**<br>
  1. **source**  <i>` !(Object|function) `</i>
  2. **iteratee**  <i>` function(*=, string=, !(Object|function)=) `</i>

    The iteratee must be a function with the optional params - value, key, source. Note this method lazily clones the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  3. **thisArg**  <i>` Object= `</i>

    If thisArg is supplied the iteratee is bound to its value.


**Returns**
<i>!Object</i>


## remap.array
A shortcut for making a new array by invoking an action over the values of an existing array-like object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/remap/remap.array.js)

**Params**<br>
  1. **source**  <i>` (!Object|function|string) `</i>

    If source is a string it is converted to an array using one of the following values as the separator (values listed in order of rank):
      - `", "`
      - `","`
      - `"|"`
      - `" "`
  2. **iteratee**  <i>` function(*=, number=, !Array=)= `</i>

    The iteratee must be a function with the optional params - value, index, source. Note this method lazily slices the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  3. **thisArg**  <i>` Object= `</i>

    If thisArg is supplied the iteratee is bound to its value.


**Returns**
<i>!Array</i>


## remap.string
A shortcut for [String.prototype.replace](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace) that defaults to global replacements instead of only the first.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/remap/remap.string.js)

**Params**<br>
  1. **source**  <i>` string `</i>
  2. **pattern**  <i>` * `</i>

    If not a RegExp the pattern is converted to a string.
  3. **replacement**  <i>` * `</i>

    If not a string or function the replacement is converted to a string. For details about using replacement functions see [String.prototype.replace function param](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace#Specifying_a_function_as_a_parameter).
  4. **thisArg**  <i>` Object= `</i>

    If thisArg is supplied the replacement function is bound to its value.


**Returns**
<i>string</i>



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