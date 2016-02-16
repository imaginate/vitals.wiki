# vitals.cut [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [cut](#cut) | [base][base] |  |
| [cut.property](#cutproperty) | [base][base] | cut.prop |
| [cut.key](#cutkey) | [base][base] |  |
| [cut.index](#cutindex) | [base][base] | cut.i |
| [cut.type](#cuttype) | [base][base] |  |
| [cut.value](#cutvalue) | [base][base] | cut.val |
| [cut.pattern](#cutpattern) | [base][base] |  |
| [cut.properties](#cutproperties) | [base][base] | cut.props |
| [cut.keys](#cutkeys) | [base][base] |  |
| [cut.indexes](#cutindexes) | [base][base] | cut.ii |
| [cut.values](#cutvalues) | [base][base] | cut.vals |
| [cut.patterns](#cutpatterns) | [base][base] |  |


## cut
Removes properties from an object/array or substring patterns from a string and returns the amended source.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array|string) `</i>
  2. **vals**  <i>` ...* `</i>

    If only one val is provided and it is an array it is considered an array of vals. Details are as follows (per source type):
      - object source:
        - leading val is RegExp: This method will delete all properties with keys that [match](https://github.com/imaginate/vitals/wiki/method-has#haspattern) each val. If any following vals are not a RegExp they are converted to a string.
        - leading val is string: This method will delete all properties where `key === val`. All vals are converted to a string.
        - leading val is function: The val is considered a filter function (i.e. if it returns false the property is deleted). It has the optional params - value, key, source. Note this method lazily clones the source based on the filter's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the filter ensure to define the filter's third param so you can safely assume all references to the source are its original values).
        - all other cases: This method will delete all properties where `value === val`.
      - array source:
        - all vals are numbers: This method will splice from the source each corresponding index.
        - leading val is function: The val is considered a filter function (i.e. if it returns false the property is spliced from the source). It has the optional params - value, index, source. Note this method lazily clones the source based on the filter's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the filter ensure to define the filter's third param so you can safely assume all references to the source are its original values).
        - all other cases: This method will splice from the source all properties where `value === val`.
      - string source: All vals that are not a RegExp or string are converted to a string. Each matching substring is removed from the source.
  3. **thisArg**  <i>` Object= `</i>

    If source is an object/array, val is a filter function, and thisArg is defined the filter is bound to its value.


**Returns**
<i>!(Object|function|Array|string)</i>

The amended source.


## cut.property
Removes a property from an object/array and returns the object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.property.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array) `</i>
  2. **val**  <i>` * `</i>

    The details are as follows (per source type):
      - object source:
        - val is RegExp: This method will delete all properties with a key that [matches](https://github.com/imaginate/vitals/wiki/method-has#haspattern) the val.
        - val is string: This method will delete all properties where `key === val`.
        - val is function: The val is considered a filter function (i.e. if it returns false the property is deleted). It has the optional params - value, key, source. Note this method lazily clones the source based on the filter's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the filter ensure to define the filter's third param so you can safely assume all references to the source are its original values).
        - all other cases: This method will delete all properties where `value === val`.
      - array source:
        - val is number: This method will splice the index from the source.
        - val is function: The val is considered a filter function (i.e. if it returns false the property is spliced from the source). It has the optional params - value, index, source. Note this method lazily clones the source based on the filter's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) (i.e. if you alter the source object within the filter ensure to define the filter's third param so you can safely assume all references to the source are its original values).
        - all other cases: This method will splice from the source all properties where `value === val`.
  3. **thisArg**  <i>` Object= `</i>

    If val is a filter function and thisArg is defined the filter is bound to its value.


**Returns**
<i>!(Object|function|Array)</i>


## cut.key
Removes a property by key from an object and returns the object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.key.js)

**Params**<br>
  1. **source**  <i>` !(Object|function) `</i>
  2. **key**  <i>` * `</i>

    If the key is not a string it is converted to a string. If the key exists in the source object it is deleted.


**Returns**
<i>!(Object|function)</i>


## cut.index
Removes a property by index from an array and returns the array. If an array-like object is supplied it is sliced before removing the property.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.index.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array) `</i>
  2. **index**  <i>` number `</i>

    The index to remove.
  3. **toIndex**  <i>` number= `</i>

    If defined all indexes from index to toIndex (not including toIndex) are removed.


**Returns**
<i>!Array</i>


## cut.type
Removes all properties from an object/array with a value that matches a given type and returns the object. This method uses [vitals.is](https://github.com/imaginate/vitals/wiki/method-is) to complete type checks.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.type.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array) `</i>
  2. **type**  <i>` string `</i>

    The type to check for. Refer to [vitals.is](https://github.com/imaginate/vitals/wiki/method-is) for acceptable options.


**Returns**
<i>!(Object|function|Array)</i>


## cut.value
Removes all properties from an object/array with a value and returns the object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.value.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array) `</i>
  2. **val**  <i>` * `</i>


**Returns**
<i>!(Object|function|Array)</i>


## cut.pattern
Removes a pattern from a string and returns the amended string.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.pattern.js)

**Params**<br>
  1. **source**  <i>` string `</i>
  2. **pattern**  <i>` * `</i>

    If pattern is not a string or RegExp it is converted to a string.


**Returns**
<i>string</i>


## cut.properties
Removes properties from an object/array and returns the object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.properties.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array) `</i>
  2. **vals**  <i>` ...* `</i>

    If only one val is provided and it is an array it is considered an array of vals. Details are as follows (per source type):
      - object source:
        - leading val is RegExp: This method will delete all properties with keys that [match](https://github.com/imaginate/vitals/wiki/method-has#haspattern) each val. If any following vals are not a RegExp they are converted to a string.
        - leading val is string: This method will delete all properties where `key === val`. All vals are converted to a string.
        - all other cases: This method will delete all properties where `value === val`.
      - array source:
        - all vals are numbers: This method will splice from the source each corresponding index.
        - all other cases: This method will splice from the source all properties where `value === val`.


**Returns**
<i>!(Object|function|Array)</i>


## cut.keys
Removes properties by key from an object and returns the object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.keys.js)

**Params**<br>
  1. **source**  <i>` !(Object|function) `</i>
  2. **keys**  <i>` ...* `</i>

    If only one key is provided and it is an array it is considered an array of keys. If a key is not a string it is converted to a string. If the key exists in the source object it is deleted.


**Returns**
<i>!(Object|function)</i>


## cut.indexes
Removes properties by index from an array and returns the array. If an array-like object is supplied it is sliced before completing the cut.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.indexes.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array) `</i>
  2. **indexes**  <i>` ...number `</i>

    If only one index is provided and it is an array it is considered an array of indexes. The indexes to remove.


**Returns**
<i>!Array</i>


## cut.values
Removes all properties from an object/array with a value and returns the object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.values.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|Array) `</i>
  2. **vals**  <i>` ...* `</i>

    If only one val is provided and it is an array it is considered an array of vals.


**Returns**
<i>!(Object|function|Array)</i>


## cut.patterns
Removes patterns from a string and returns the amended string.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/cut/cut.patterns.js)

**Params**<br>
  1. **source**  <i>` string `</i>
  2. **patterns**  <i>` ...* `</i>

    If only one pattern is provided and it is an array it is considered an array of patterns. If a pattern is not a string or RegExp it is converted to a string.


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