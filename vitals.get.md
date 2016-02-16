# vitals.get [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [get](#get) | [base][base] |  |
| [get.keys](#getkeys) | [base][base] |  |
| [get.keys.byKey](#getkeysbyKey) | [base][base] |  |
| [get.keys.byValue](#getkeysbyValue) | [base][base] | get.keys.byVal |
| [get.indexes](#getindexes) | [base][base] | get.ii |
| [get.values](#getvalues) | [base][base] | get.vals |
| [get.file](#getfile) | [fs][fs] |  |
| [get.dirpaths](#getdirpaths) | [fs][fs] |  |
| [get.filepaths](#getfilepaths) | [fs][fs] |  |


## get
Gets keys, indexes, values, or substrings from an object, array, or string.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/get/get.js)

**Params**<br>
  1. **source**  <i>` ?(Object|function|Array|string) `</i>

    If no val param is defined this method will return the following values (per source type):
      - object source: array of own keys
      - array source:  array of indexes
      - string source: an error (i.e. a val is required for string sources)
  2. **val**  <i>` *= `</i>

    For a RegExp val and object/string source this method will return the following values (per source type):
      - object: an array of source values where the key [matches](https://github.com/imaginate/vitals/wiki/method-has#haspattern) the val
      - string: an array of substrings that [match](https://github.com/imaginate/vitals/wiki/method-has#haspattern) the val Otherwise this method will return the following values (per source type):
      - object: an array of source keys where the `value === val`
      - array:  an array of source indexes where the `value === val`
      - string: an array of starting indexes where the `substring == val`


**Returns**
<i>Array</i>


## get.keys
Gets an array of keys from an object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/get/get.keys.js)

**Params**<br>
  1. **source**  <i>` !(Object|function) `</i>

    If no val param is defined this method will return an array of all an object's own keys.
  2. **val**  <i>` *= `</i>

    This method will return an array of source keys where the key [matches](https://github.com/imaginate/vitals/wiki/method-has#haspattern) the val if the val is a RegExp. Otherwise this method will return an array of source keys where the `value == val`.


**Returns**
<i>!Array</i>


## get.keys.byKey
Gets an array of keys from an object that [match](https://github.com/imaginate/vitals/wiki/method-has#haspattern) a pattern.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/get/get.keys.byKey.js)

**Params**<br>
  1. **source**  <i>` !(Object|function) `</i>
  2. **pattern**  <i>` * `</i>

    If pattern is not a RegExp or string it is converted to a string.


**Returns**
<i>!Array<string></i>


## get.keys.byValue
Gets an array of keys from an object where the `value === val`.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/get/get.keys.byValue.js)

**Params**<br>
  1. **source**  <i>` !(Object|function) `</i>
  2. **val**  <i>` * `</i>


**Returns**
<i>!Array</i>


## get.indexes
Gets an array of indexes from an array or string by value/pattern.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/get/get.indexes.js)

**Params**<br>
  1. **source**  <i>` !(Object|string) `</i>

    If no val param is defined this method will return an array of all an array's indexes or throw an error if the source is a string.
  2. **val**  <i>` *= `</i>

    This method returns the indexes by one of the following (per source type):
      - array:  Return an array of indexes where the `value === val`.
      - string: A non-regex val is converted to a string and then an array of starting indexes that [match](https://github.com/imaginate/vitals/wiki/method-has#haspattern) the val are returned.


**Returns**
<i>!Array</i>


## get.values
Gets an array of values/substrings from an object or string.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/get/get.values.js)

**Params**<br>
  1. **source**  <i>` !(Object|function|string) `</i>

    If no val param is defined this method will return an array of all the object's values or an error if the source is a string.
  2. **val**  <i>` *= `</i>

    If the val is not a RegExp or string it is converted to a string. This method will return the following values (per source type):
      - object: an array of source values where the key [matches](https://github.com/imaginate/vitals/wiki/method-has#haspattern) the val
      - string: an array of substrings that [match](https://github.com/imaginate/vitals/wiki/method-has#haspattern) the val


**Returns**
<i>!Array</i>


## get.file
Gets the contents of a file.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/get/get.file.js)

**Params**<br>
  1. **filepath**  <i>` string `</i>
  2. **opts**  <i>` (boolean|Object)= `</i>

    A boolean value sets opts.buffer.
    - **opts.buffer**  <i>` boolean= `</i>

      default value: ` false `

       If `true` a buffer is returned.
    - **opts.encoding**  <i>` string= `</i>

      default value: ` "utf8" `
    - **opts.eol**  <i>` ?string= `</i>

      default value: ` "LF" `

       The end of line character to use when normalizing the result. If opts.eol is `null` no normalization is completed. Optional values: ` "LF", "CR", "CRLF" `


**Returns**
<i>(!Buffer|string)</i>


## get.dirpaths
Gets all of the directory paths in a directory.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/get/get.dirpaths.js)

**Params**<br>
  1. **dirpath**  <i>` string `</i>

    Must be a valid directory.
  2. **opts**  <i>` (boolean|Object)= `</i>

    A boolean value sets opts.deep.
    - **opts.deep**  <i>` boolean= `</i>

      default value: ` false `

       Whether to include sub directories.
    - **opts.recursive**  <i>` boolean= `</i>

      Alias for opts.deep.
    - **opts.base**  <i>` boolean= `</i>

      default value: ` false `

       Whether to append the base dirpath to the results.
    - **opts.basepath**  <i>` boolean= `</i>

      Alias for opts.base.
    - **opts.validDirs**  <i>` (RegExp|Array<string>|?string)= `</i>

      If string use `"|"` to separate valid directory names.
    - **opts.invalidDirs**  <i>` (RegExp|Array<string>|?string)= `</i>

      If string use `"|"` to separate invalid directory names.


**Returns**
<i>!Array<string></i>


## get.filepaths
Gets all of the file paths in a directory.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/get/get.filepaths.js)

**Params**<br>
  1. **dirpath**  <i>` string `</i>

    Must be a valid directory.
  2. **opts**  <i>` (boolean|Object)= `</i>

    A boolean value sets opts.deep.
    - **opts.deep**  <i>` boolean= `</i>

      default value: ` false `

       Whether to include sub-directory files.
    - **opts.recursive**  <i>` boolean= `</i>

      Alias for opts.deep.
    - **opts.base**  <i>` boolean= `</i>

      default value: ` false `

       Whether to append the base dirpath to the results.
    - **opts.basepath**  <i>` boolean= `</i>

      Alias for opts.base.
    - **opts.validDirs**  <i>` (RegExp|Array<string>|?string)= `</i>
    - **opts.validExts**  <i>` (RegExp|Array<string>|?string)= `</i>

      [.]ext
    - **opts.validNames**  <i>` (RegExp|Array<string>|?string)= `</i>

      filename
    - **opts.validFiles**  <i>` (RegExp|Array<string>|?string)= `</i>

      filename.ext
    - **opts.invalidDirs**  <i>` (RegExp|Array<string>|?string)= `</i>
    - **opts.invalidExts**  <i>` (RegExp|Array<string>|?string)= `</i>

      [.]ext
    - **opts.invalidNames**  <i>` (RegExp|Array<string>|?string)= `</i>

      filename
    - **opts.invalidFiles**  <i>` (RegExp|Array<string>|?string)= `</i>

      filename.ext


**Returns**
<i>!Array<string></i>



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