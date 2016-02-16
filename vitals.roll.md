# vitals.roll [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [roll](#roll) | [base][base] |  |
| [roll.up](#rollup) | [base][base] |  |
| [roll.down](#rolldown) | [base][base] |  |


## roll
A shortcut for deriving a result by iterating over object maps, arrays, or cycles.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/roll/roll.js)

**Params**<br>
  1. **base**  <i>` *= `</i>

    If defined it is the base value. Note that for number sources (i.e. cycles) a base is required.
  2. **source**  <i>` !(Object|function|Array|number) `</i>

    Details per type:
      - object source: Iterates over all properties in random order.
      - array source:  Iterates over all indexed properties from 0 to length.
      - number source: Iterates over all cycles.
  3. **iteratee**  <i>` function(*=, *=, (string|number)=, !(Object|function)=) `</i>

     It has the optional params - previousValue, currentValue, key/index, and source. Note this method lazily clones the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's fourth param so you can safely assume all references to the source are its original values).
  4. **thisArg**  <i>` Object= `</i>

    If defined the iteratee is bound to this value.


**Returns**
<i>*</i>


## roll.up
A shortcut for deriving a sum by iterating over object maps, arrays, or cycles.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/roll/roll.up.js)

**Params**<br>
  1. **base**  <i>` *= `</i>

    If defined it is the base value. Note that for number sources (i.e. cycles) a base is required.
  2. **source**  <i>` !(Object|function|Array|number) `</i>

    Details per type:
      - object source: Iterates over all properties in random order.
      - array source:  Iterates over all indexed properties from 0 to length.
      - number source: Iterates over all cycles.
  3. **iteratee**  <i>` function(*=, (string|number)=, !(Object|function)=) `</i>

    It has the optional params - value, key/index, source. Note this method lazily clones the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  4. **thisArg**  <i>` Object= `</i>

    If defined the iteratee is bound to this value.


**Returns**
<i>*</i>


## roll.down
A shortcut for deriving a difference by iterating over object maps, arrays, or cycles.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/roll/roll.down.js)

**Params**<br>
  1. **base**  <i>` *= `</i>

    If defined it is the base value. Note that for number sources (i.e. cycles) a base is required.
  2. **source**  <i>` !(Object|function|Array|number) `</i>

    Details per type:
      - object source: Iterates over all properties in random order.
      - array source:  Iterates over all indexed properties from 0 to length.
      - number source: Iterates over all cycles.
  3. **iteratee**  <i>` function(*=, (string|number)=, !(Object|function)=) `</i>

    It has the optional params - value, key/index, source. Note this method lazily clones the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  4. **thisArg**  <i>` Object= `</i>

    If defined the iteratee is bound to this value.


**Returns**
<i>*</i>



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