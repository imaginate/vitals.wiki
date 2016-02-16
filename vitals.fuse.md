# vitals.fuse [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [fuse](#fuse) | [base][base] |  |
| [fuse.value](#fusevalue) | [base][base] | fuse.val |
| [fuse.value.start](#fusevaluestart) | [base][base] | fuse.value.top |
| [fuse.object](#fuseobject) | [base][base] | fuse.obj |
| [fuse.array](#fusearray) | [base][base] | fuse.arr |
| [fuse.string](#fusestring) | [base][base] | fuse.str |


## fuse
Merges objects, concatenates arrays, appends properties, and combines strings.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fuse/fuse.js)

**Params**<br>
  1. **dest**  <i>` !(Object|function|Array|string) `</i>
  2. **vals**  <i>` ...* `</i>

    All rules occur in order of appearance. For object and array dest types `null` is skipped. Remaining details per dest type:
      - object: If only one val is provided and it is an array it is considered an array of vals. Object vals are merged with the dest. All other values are converted to strings and appended as new keys (if the key exists on the dest the property's value is replaced with undefined).
      - array: Array vals are concatenated to the dest. All other values are pushed to the dest.
      - string: If only one val is provided and it is an array it is considered an array of vals. All non-string vals are converted to strings and appended to the dest.


**Returns**
<i>!(Object|function|Array|string)</i>


## fuse.value
Appends properties and combines strings.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fuse/fuse.value.js)

**Params**<br>
  1. **dest**  <i>` !(Object|function|Array|string) `</i>
  2. **vals**  <i>` ...* `</i>

    Details per dest type:
      - object: All vals are converted to strings and appended as new keys (if the key exists on the dest the property's value is replaced with undefined).
      - array: All vals are pushed to the dest.
      - string: All vals are converted to strings and appended to the dest.


**Returns**
<i>!(Object|function|Array|string)</i>


## fuse.value.start
Appends properties and combines strings to the start of their destination.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fuse/fuse.value.start.js)

**Params**<br>
  1. **dest**  <i>` !(Object|function|Array|string) `</i>
  2. **vals**  <i>` ...* `</i>

    Details per dest type:
      - object: All vals are converted to strings and appended as new keys (if the key exists on the dest the property's value remains unchanged).
      - array: All vals are unshifted to the dest.
      - string: All vals are converted to strings and appended to the beginning of the dest.


**Returns**
<i>!(Object|function|Array|string)</i>


## fuse.object
Appends properties/keys to an object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fuse/fuse.object.js)

**Params**<br>
  1. **dest**  <i>` !(Object|function) `</i>
  2. **vals**  <i>` ...* `</i>

    Any vals that are `null` are skipped. All other vals that are not objects are converted to a string and appended as new keys (if the key exists on the dest the key's value is replaced with undefined). If only one val is provided and it is an array then it is considered an array of vals. All object vals are merged with the dest (if the key exists on the dest the key's value is with replaced with the value from the merged object).


**Returns**
<i>!(Object|function)</i>


## fuse.array
Appends values to an array and concatenates arrays.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fuse/fuse.array.js)

**Params**<br>
  1. **dest**  <i>` !Array `</i>
  2. **vals**  <i>` ...* `</i>

    Details per val type:
      - null:  All null vals are skipped.
      - array: All array vals are concatenated to the dest.
      - other: All other vals are pushed to the dest array.


**Returns**
<i>!Array</i>


## fuse.string
Appends strings to a string.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/fuse/fuse.string.js)

**Params**<br>
  1. **dest**  <i>` string `</i>
  2. **vals**  <i>` ...* `</i>

    All non-string vals are converted to strings.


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