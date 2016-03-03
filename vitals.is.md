# vitals.is [![npm version](https://img.shields.io/badge/npm-4.1.2-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [is](#is) | [base][base] |  |
| [is.null](#isnull) | [base][base] | is.nil |
| [is.undefined](#isundefined) | [base][base] |  |
| [is.boolean](#isboolean) | [base][base] | is.bool |
| [is.string](#isstring) | [base][base] | is.str |
| [is._string](#is_string) | [base][base] | is._str |
| [is.number](#isnumber) | [base][base] | is.num |
| [is._number](#is_number) | [base][base] | is._num |
| [is.nan](#isnan) | [base][base] |  |
| [is.object](#isobject) | [base][base] | is.obj |
| [is._object](#is_object) | [base][base] | is._obj |
| [is.func](#isfunc) | [base][base] | is.function, is.fn |
| [is.array](#isarray) | [base][base] | is.arr |
| [is._array](#is_array) | [base][base] | is._arr |
| [is.regexp](#isregexp) | [base][base] | is.regex, is.re |
| [is.date](#isdate) | [base][base] |  |
| [is.error](#iserror) | [base][base] | is.err |
| [is.args](#isargs) | [base][base] |  |
| [is.document](#isdocument) | [base][base] | is.doc |
| [is.element](#iselement) | [base][base] | is.elem |
| [is.empty](#isempty) | [base][base] |  |
| [is.frozen](#isfrozen) | [base][base] |  |
| [is.whole](#iswhole) | [base][base] |  |
| [is.odd](#isodd) | [base][base] |  |
| [is.even](#iseven) | [base][base] |  |
| [is.buffer](#isbuffer) | [fs][fs] | is.buf |
| [is.directory](#isdirectory) | [fs][fs] | is.dir |
| [is.file](#isfile) | [fs][fs] |  |


## is
Checks if a value(s) is one of the provided types. See the [type docs](https://github.com/imaginate/vitals/wiki/vitals.is-types) for all available options. Note that all object types are nullable by default (i.e. `null` will return `true`).

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.js)

**Params**<br>
  1. **types**  <i>` string `</i>

    The valid data types. See the [type docs](https://github.com/imaginate/vitals/wiki/vitals.is-types) for all options.
  2. **val**  <i>` ...* `</i>

    The value to evaluate. If multiple values are provided all must pass the type check to return true.


**Returns**
<i>boolean</i>

The evaluation result.


## is.null
Checks if a value(s) is `null`.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.null.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.undefined
Checks if a value(s) is `undefined`.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.undefined.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.boolean
Checks if a value(s) is a boolean.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.boolean.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.string
Checks if a value(s) is a string.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.string.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is._string
Checks if a value(s) is a non-empty string.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is._string.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.number
Checks if a value(s) is a number.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.number.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is._number
Checks if a value(s) is a number and not `0`.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is._number.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.nan
Checks if a value(s) is `NaN`.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.nan.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.object
Checks if a value(s) is an object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.object.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is._object
Checks if a value(s) is an object or function.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is._object.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.func
Checks if a value(s) is a function. Note that `vitals.is.function` is not valid in ES3 and some ES5 browser environments. Use `vitals.is.func` for browser safety.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.func.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.array
Checks if a value(s) is an `Array` instance.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.array.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is._array
Checks if a value(s) is an `Array` or `Arguments` instance.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is._array.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.regexp
Checks if a value(s) is a `RegExp` instance.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.regexp.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.date
Checks if a value(s) is a `Date` instance.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.date.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.error
Checks if a value(s) is an `Error` instance.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.error.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.args
Checks if a value(s) is an `Arguments` instance.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.args.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.document
Checks if a value(s) is a DOM `Document` instance.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.document.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.element
Checks if a value(s) is a DOM `Element` instance.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.element.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.empty
Checks if a value(s) is considered empty.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.empty.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>

Returns `false` if value is one of the following:

```javascript
0, "", {}, [], null, undefined, false, NaN, function(){...}
```
 Note that for functions this method checks whether it has any defined params:

```javascript
function empty(){}
function notEmpty(param){}
```



## is.frozen
Checks if a value(s) is [frozen](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/isFrozen).

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.frozen.js)

**Params**<br>
  1. **val**  <i>` ...(Object|?function) `</i>


**Returns**
<i>boolean</i>


## is.whole
Checks if a number(s) is whole (i.e. has no decimal). Zero and non-decimal negative numbers will return `true`.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.whole.js)

**Params**<br>
  1. **val**  <i>` ...number `</i>


**Returns**
<i>boolean</i>


## is.odd
Checks if a number(s) is odd.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.odd.js)

**Params**<br>
  1. **val**  <i>` ...number `</i>

    Each val must be a whole number.


**Returns**
<i>boolean</i>


## is.even
Checks if a number(s) is even.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.even.js)

**Params**<br>
  1. **val**  <i>` ...number `</i>

    Each val must be a whole number.


**Returns**
<i>boolean</i>


## is.buffer
Checks if a value(s) is a `Buffer` instance.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.buffer.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.directory
Checks if a value(s) is a valid directory-path.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.directory.js)

**Params**<br>
  1. **dirpath**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.file
Checks if a value(s) is a valid file-path.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.file.js)

**Params**<br>
  1. **filepath**  <i>` ...* `</i>


**Returns**
<i>boolean</i>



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