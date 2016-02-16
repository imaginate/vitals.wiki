# vitals.copy [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [copy](#copy) | [base][base] |  |
| [copy.object](#copyobject) | [base][base] | copy.obj |
| [copy.array](#copyarray) | [base][base] | copy.arr\|copy.args |
| [copy.regexp](#copyregexp) | [base][base] | copy.re\|copy.regex |
| [copy.func](#copyfunc) | [base][base] | copy.fn\|copy.function |
| [copy.file](#copyfile) | [fs][fs] |  |
| [copy.directory](#copydirectory) | [fs][fs] | copy.dir |


## copy
Returns a copy of the given value.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.js)

**Params**<br>
  1. **val**  <i>` * `</i>
  2. **deep**  <i>` boolean= `</i>


**Returns**
<i>*</i>


## copy.object
Creates a new object with the properties of the given object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.object.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **deep**  <i>` boolean= `</i>


**Returns**
<i>!Object</i>


## copy.array
Creates a new array with the properties of the given object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.array.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **deep**  <i>` boolean= `</i>


**Returns**
<i>!Array</i>


## copy.regexp
Creates a new RegExp from a given RegExp.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.regexp.js)

**Params**<br>
  1. **regex**  <i>` !RegExp `</i>
  2. **forceGlobal**  <i>` boolean= `</i>


**Returns**
<i>!RegExp</i>


## copy.func
Creates a new function with the properties of the given function. Use copy.func instead of copy.function in ES3 browser environments for compatibility.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.func.js)

**Params**<br>
  1. **func**  <i>` function `</i>
  2. **deep**  <i>` boolean= `</i>


**Returns**
<i>function</i>


## copy.file
Copy the contents of a file to a new or existing file.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.file.js)

**Params**<br>
  1. **source**  <i>` string `</i>

    Must be a valid filepath to an existing file.
  2. **dest**  <i>` string `</i>

    Must be a valid filepath to a new or existing file, a valid dirpath to an existing directory, or a valid dirpath to a new directory noted by ending with a slash.
  3. **opts**  <i>` (boolean|Object)= `</i>

    A boolean value sets opts.buffer.
    - **opts.buffer**  <i>` boolean= `</i>

      default value: ` true `

       Use and return a buffer.
    - **opts.encoding**  <i>` string= `</i>

      default value: ` "utf8" `

       - Only applies if opts.buffer is false.
    - **opts.eol**  <i>` ?string= `</i>

      default value: ` "LF" `

       The end of line character to use when normalizing a string result. If opts.buffer is true or opts.eol is null no normalization is completed. Optional values: ` "LF", "CR", "CRLF" `


**Returns**
<i>(!Buffer|string)</i>

The contents of the source.


## copy.directory
Copy all of the files in a directory to another directory.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.directory.js)

**Params**<br>
  1. **source**  <i>` string `</i>

    Must be a valid dirpath to an existing directory.
  2. **dest**  <i>` string `</i>

    Must be a valid dirpath to an existing directory or a valid dirpath to a new directory noted by ending with a slash.
  3. **opts**  <i>` (boolean|Object)= `</i>

    A boolean value sets opts.deep.
    - **opts.deep**  <i>` boolean= `</i>

      default value: ` false `

       Whether to include sub directories.
    - **opts.recursive**  <i>` boolean= `</i>

      Alias for opts.deep.
    - **opts.buffer**  <i>` boolean= `</i>

      default value: ` true `

       Use a buffer.
    - **opts.encoding**  <i>` string= `</i>

      default value: ` "utf8" `

       Only applies if opts.buffer is false.
    - **opts.eol**  <i>` ?string= `</i>

      default value: ` "LF" `

       The end of line character to use when normalizing a string result. If opts.buffer is true or opts.eol is null no normalization is completed. Optional values: ` "LF", "CR", "CRLF" `


**Returns**
<i>!Array</i>

The filepaths copied to the dest.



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