# vitals.fill [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [fill](#fill) | [base][base] |  |
| [fill.object](#fillobject) | [base][base] | fill.obj |
| [fill.array](#fillarray) | [base][base] | fill.arr |
| [fill.string](#fillstring) | [base][base] | fill.str |


## fill
Fills an array, object, or string with specified values.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fill/fill.js)

**Params**<br>
  1. **source**  <i>` ?(Array|Object|function|number) `</i>

    If source is a number returns a new string filled with the value x times.
  2. **keys**  <i>` (!Array|string)= `</i>

    Only use with an object/function source. If provided it is converted to an array of keys to limit the object fill to. The chars in the following list can be used as the separator for keys in a keys string (chars listed in order of rank): ` ", "  ","  "|"  " " `
  3. **val**  <i>` * `</i>

    The value to fill the array, object, or string with.
  4. **start**  <i>` number= `</i>

    default value: ` 0 `

     Only for use with source arrays.
  5. **end**  <i>` number= `</i>

    default value: ` source.length `

     Only for use with source arrays.


**Returns**
<i>?(Array|Object|function|string)</i>


## fill.object
Fills an existing object/function with specified keys and values.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fill/fill.object.js)

**Params**<br>
  1. **obj**  <i>` !(Object|function) `</i>
  2. **keys**  <i>` (!Array|string)= `</i>

    If provided it is converted to an array of keys to limit the object fill to. The chars in the following list can be used as the separator for keys in a keys string (chars listed in order of rank): ` ", "  ","  "|"  " " `
  3. **val**  <i>` * `</i>


**Returns**
<i>!(Object|function)</i>


## fill.array
Fills an existing or new array with specified values.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fill/fill.array.js)

**Params**<br>
  1. **arr**  <i>` !(Array|number) `</i>

    If number makes new array with arr length.
  2. **val**  <i>` * `</i>
  3. **start**  <i>` number= `</i>

    default value: ` 0 `
  4. **end**  <i>` number= `</i>

    default value: ` arr.length `


**Returns**
<i>!Array</i>


## fill.string
Fills a new string with specified values.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fill/fill.string.js)

**Params**<br>
  1. **count**  <i>` number `</i>
  2. **val**  <i>` * `</i>

    All val types are converted to string via `String(val)`.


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