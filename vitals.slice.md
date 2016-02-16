# vitals.slice [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [slice](#slice) | [base][base] |  |
| [slice.array](#slicearray) | [base][base] | slice.arr |
| [slice.string](#slicestring) | [base][base] | slice.str |


## slice
A shortcut for [Array.prototype.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice) and [String.prototype.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/slice).

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/slice/slice.js)

**Params**<br>
  1. **source**  <i>` ?(Object|Array|function|string) `</i>
  2. **start**  <i>` number= `</i>

    default value: ` 0 `
  3. **end**  <i>` number= `</i>

    default value: ` source.length `


**Returns**
<i>?(Array|string)</i>


## slice.array
A shortcut for [Array.prototype.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice).

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/slice/slice.array.js)

**Params**<br>
  1. **source**  <i>` ?(Object|Array|function) `</i>
  2. **start**  <i>` number= `</i>

    default value: ` 0 `
  3. **end**  <i>` number= `</i>

    default value: ` source.length `


**Returns**
<i>!Array</i>


## slice.string
A shortcut for [String.prototype.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/slice).

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/slice/slice.string.js)

**Params**<br>
  1. **str**  <i>` string `</i>
  2. **start**  <i>` number= `</i>

    default value: ` 0 `
  3. **end**  <i>` number= `</i>

    default value: ` str.length `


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