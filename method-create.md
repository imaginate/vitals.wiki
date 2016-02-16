# vitals.create [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [create](#create) | [strict][strict] |  |
| [create.object](#createobject) | [strict][strict] | create.obj |


## create
A shortcut for [Object.create](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create) that includes easier value assignment, strong type assignment, and more flexible default descriptor options. Note that this method uses [vitals.amend](https://github.com/imaginate/vitals/wiki/method-amend) for assigning properties to the new object. See [vitals.amend](https://github.com/imaginate/vitals/wiki/method-amend) for documentation about the property params.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/create/create.js)

**Params**<br>
  1. **proto**  <i>` Object `</i>
  2. **props**  <i>` !(Object<string, *>|Array<string>|string) `</i>
  3. **val**  <i>` *= `</i>
  4. **descriptor**  <i>` !Object= `</i>
  5. **strongType**  <i>` string= `</i>
  6. **setter**  <i>` function(*, *): *= `</i>


**Returns**
<i>!Object</i>


## create.object
A shortcut for [Object.create](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create) that includes easier value assignment, strong type assignment, and more flexible default descriptor options. Note that this method uses [vitals.amend](https://github.com/imaginate/vitals/wiki/method-amend) for assigning properties to the new object. See [vitals.amend](https://github.com/imaginate/vitals/wiki/method-amend) for documentation about the property params.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/create/create.object.js)

**Params**<br>
  1. **proto**  <i>` Object `</i>
  2. **props**  <i>` !(Object<string, *>|Array<string>|string) `</i>
  3. **val**  <i>` *= `</i>
  4. **descriptor**  <i>` !Object= `</i>
  5. **strongType**  <i>` string= `</i>
  6. **setter**  <i>` function(*, *): *= `</i>


**Returns**
<i>!Object</i>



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