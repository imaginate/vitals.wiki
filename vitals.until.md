# vitals.until [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [until](#until) | [base][base] |  |
| [until.object](#untilobject) | [base][base] | until.obj |
| [until.array](#untilarray) | [base][base] | until.arr |
| [until.cycle](#untilcycle) | [base][base] | until.time |


## until
A shortcut for iterating over object maps, arrays, or cycles until an end value is returned.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/until/until.js)

**Params**<br>
  1. **end**  <i>` * `</i>

    A value that ends the iteration if returned by the iteratee.
  2. **source**  <i>` !(Object|function|Array|number|string)= `</i>

    If the source is defined the iteration will also stop as follows (per source type):
      - object source: Ends after all properties are visited.
      - array source:  Ends after all indexes are visited.
      - number source: Ends after the count of cycles equals the source.
      - string source: Converted to an array source using one of the following values as the separator (values listed in order of rank):
        - `", "`
        - `","`
        - `"|"`
        - `" "`
  3. **iteratee**  <i>` function(*=, (string|number)=, (!Object|function)=) `</i>

    It has the optional params - value, key/index, source. Note this method lazily clones the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  4. **thisArg**  <i>` Object= `</i>

    If defined the iteratee is bound to this value.


**Returns**
<i>boolean</i>

This method will return true if the iteratee returns the end value or false if the iteratee does not.


## until.object
A shortcut for iterating over object maps until an end value is returned or all properties are visited.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/until/until.object.js)

**Params**<br>
  1. **end**  <i>` * `</i>

    A value that ends the iteration if returned by the iteratee.
  2. **obj**  <i>` (!Object|function) `</i>
  3. **iteratee**  <i>` function(*=, string=, (!Object|function)=) `</i>

    The iteratee must be a function with the optional params - value, key, source. Note this method lazily clones the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  4. **thisArg**  <i>` Object= `</i>


**Returns**
<i>boolean</i>

If the iteration is terminated by the end value this method will return true. Otherwise if all the properties are visited this method will return false.


## until.array
A shortcut for iterating over array-like objects until an end value is returned or all indexed values are visited.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/until/until.array.js)

**Params**<br>
  1. **end**  <i>` * `</i>

    A value that ends the iteration if returned by the iteratee.
  2. **source**  <i>` (!Object|function|string) `</i>

    If source is a string it is converted to an array source using one of the following values as the separator (values listed in order of rank):
      - `", "`
      - `","`
      - `"|"`
      - `" "`
  3. **iteratee**  <i>` function(*=, number=, !Array=) `</i>

    The iteratee must be a function with the optional params - value, index, source. Note this method lazily slices (see [vitals.copy.array](https://github.com/imaginate/vitals/wiki/vitals.copy#copyarray)) the source based on the iteratee's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the iteratee ensure to define the iteratee's third param so you can safely assume all references to the source are its original values).
  4. **thisArg**  <i>` Object= `</i>


**Returns**
<i>boolean</i>

If the iteration is terminated by the end value this method will return true. Otherwise if all the indexed values are visited this method will return false.


## until.cycle
A shortcut for invoking an action until an end value is returned or the number of cycles is reached.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/until/until.cycle.js)

**Params**<br>
  1. **end**  <i>` * `</i>

    A value that ends the iteration if returned by the iteratee.
  2. **count**  <i>` number `</i>

    The number of cycles.
  3. **action**  <i>` function(number=) `</i>
  4. **thisArg**  <i>` Object= `</i>


**Returns**
<i>boolean</i>

If the iteration is terminated by the end value this method will return true. Otherwise if the number of cycles is reached this method will return false.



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