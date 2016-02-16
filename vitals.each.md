# vitals.each [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [each](#each) | [base][base] |  |
| [each.object](#eachobject) | [base][base] | each.obj |
| [each.array](#eacharray) | [base][base] | each.arr |
| [each.cycle](#eachcycle) | [base][base] | each.time |


## each
A shortcut for iterating over object maps, arrays, or cycles.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/each/each.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array|number|string) `</i>

    Details per type:
      - object source: Iterates over all properties in random order.
      - array source:  Iterates over all indexed properties from 0 to length.
      - number source: Iterates over all cycles.
      - string source: Converted to an array source using one of the following list of values for the separator (values listed in order of rank):
        - `", "`
        - `","`
        - `"|"`
        - `" "`
  2. **iteratee**  <i>` function(*=, (string|number)=, !(Object|function)=) `</i>

    It has the optional params - value, key/index, source. Note this method lazily clones the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  3. **thisArg**  <i>` Object= `</i>

    If defined the iteratee is bound to this value.


**Returns**
<i>(Object|function|Array|undefined)</i>


## each.object
A shortcut for iterating over object maps.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/each/each.object.js)

**Params**<br>
  1. **source**  <i>` !(Object|function) `</i>
  2. **iteratee**  <i>` function(*=, string=, !(Object|function)=) `</i>

    The iteratee must be a function with the optional params - value, key, source. Note this method lazily clones the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  3. **thisArg**  <i>` Object= `</i>

    If defined the iteratee is bound to this value.


**Returns**
<i>!(Object|function)</i>


## each.array
A shortcut for iterating over array-like objects.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/each/each.array.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|string) `</i>

    If source is a string it is converted to an array using one of the following list of values for the separator (values listed in order of rank):
      - `", "`
      - `","`
      - `"|"`
      - `" "`
  2. **iteratee**  <i>` function(*=, number=, !Array=) `</i>

    The iteratee must be a function with the optional params - value, index, source. Note this method lazily slices the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  3. **thisArg**  <i>` Object= `</i>

    If defined the iteratee is bound to this value.


**Returns**
<i>!(Object|function|Array)</i>


## each.cycle
A shortcut for iterating over a set number of cycles.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/each/each.cycle.js)

**Params**<br>
  1. **count**  <i>` number `</i>
  2. **iteratee**  <i>` function(number=) `</i>
  3. **thisArg**  <i>` Object= `</i>

    If defined the iteratee is bound to this value.


**Returns**
<i>A shortcut for iterating over a set number of cycles.</i>

A shortcut for iterating over a set number of cycles.  @public @param {number} count @param {function(number=)} iteratee @param {Object=} thisArg - If defined the iteratee is bound to this value.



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