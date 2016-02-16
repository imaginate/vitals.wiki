# vitals.roll [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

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


[base]: https://github.com/imaginate/vitals/wiki/section-base
[strict]: https://github.com/imaginate/vitals/wiki/section-strict
[fs]: https://github.com/imaginate/vitals/wiki/section-fs
[shell]: https://github.com/imaginate/vitals/wiki/section-shell
[amend]: https://github.com/imaginate/vitals/wiki/method-amend
[copy]: https://github.com/imaginate/vitals/wiki/method-copy
[create]: https://github.com/imaginate/vitals/wiki/method-create
[cut]: https://github.com/imaginate/vitals/wiki/method-cut
[each]: https://github.com/imaginate/vitals/wiki/method-each
[fill]: https://github.com/imaginate/vitals/wiki/method-fill
[freeze]: https://github.com/imaginate/vitals/wiki/method-freeze
[fuse]: https://github.com/imaginate/vitals/wiki/method-fuse
[get]: https://github.com/imaginate/vitals/wiki/method-get
[has]: https://github.com/imaginate/vitals/wiki/method-has
[is]: https://github.com/imaginate/vitals/wiki/method-is
[remap]: https://github.com/imaginate/vitals/wiki/method-remap
[roll]: https://github.com/imaginate/vitals/wiki/method-roll
[run]: https://github.com/imaginate/vitals/wiki/method-run
[same]: https://github.com/imaginate/vitals/wiki/method-same
[seal]: https://github.com/imaginate/vitals/wiki/method-seal
[slice]: https://github.com/imaginate/vitals/wiki/method-slice
[to]: https://github.com/imaginate/vitals/wiki/method-to
[trim]: https://github.com/imaginate/vitals/wiki/method-trim
[until]: https://github.com/imaginate/vitals/wiki/method-until