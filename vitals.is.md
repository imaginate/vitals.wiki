# vitals.is [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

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
| [is.func](#isfunc) | [base][base] | is.function\|is.fn |
| [is.array](#isarray) | [base][base] | is.arr |
| [is._array](#is_array) | [base][base] | is._arr |
| [is.regexp](#isregexp) | [base][base] | is.regex\|is.re |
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
A shortcut for type checking values.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.js)

**Params**<br>
  1. **types**  <i>` string `</i>

    The valid data types. See [type docs](https://github.com/imaginate/vitals/wiki/method-is-types)
  2. **val**  <i>` ...* `</i>

    The value to evaluate. If multiple values are provided all must pass the type check to return true.


**Returns**
<i>boolean</i>

The evaluation result.


## is.null


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.null.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.undefined


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.undefined.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.boolean


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.boolean.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.string


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.string.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is._string
Empty strings return false in this method.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is._string.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.number


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.number.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is._number
Zeros return false in this method.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is._number.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.nan


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.nan.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.object


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.object.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is._object
Functions return true in this method.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is._object.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.func


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.func.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.array


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.array.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is._array
Arguments return true in this method.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is._array.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.regexp


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.regexp.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.date


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.date.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.error


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.error.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.args


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.args.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.document


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.document.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.element


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.element.js)

**Params**<br>
  1. **val**  <i>` ...* `</i>


**Returns**
<i>boolean</i>


## is.empty
Checks if a value is considered empty.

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


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.frozen.js)

**Params**<br>
  1. **val**  <i>` ...(Object|?function) `</i>


**Returns**
<i>boolean</i>


## is.whole


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.whole.js)

**Params**<br>
  1. **val**  <i>` ...number `</i>


**Returns**
<i>boolean</i>


## is.odd


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.odd.js)

**Params**<br>
  1. **val**  <i>` ...number `</i>

    Each value must be a whole number.


**Returns**
<i>boolean</i>


## is.even


[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/is/is.even.js)

**Params**<br>
  1. **val**  <i>` ...number `</i>

    Each value must be a whole number.


**Returns**
<i>boolean</i>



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