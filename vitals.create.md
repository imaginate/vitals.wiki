# vitals.create [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [create](#create) | [strict][strict] |  |
| [create.object](#createobject) | [strict][strict] | create.obj |


## create
A shortcut for [Object.create](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create) that includes easier value assignment, strong type assignment, and more flexible default descriptor options. Note that this method uses [vitals.amend](https://github.com/imaginate/vitals/wiki/vitals.amend) for assigning properties to the new object. See [vitals.amend](https://github.com/imaginate/vitals/wiki/vitals.amend) for documentation about the property params.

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
A shortcut for [Object.create](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create) that includes easier value assignment, strong type assignment, and more flexible default descriptor options. Note that this method uses [vitals.amend](https://github.com/imaginate/vitals/wiki/vitals.amend) for assigning properties to the new object. See [vitals.amend](https://github.com/imaginate/vitals/wiki/vitals.amend) for documentation about the property params.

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