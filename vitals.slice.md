# vitals.slice [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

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