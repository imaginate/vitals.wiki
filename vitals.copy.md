# vitals.copy [![npm version](https://img.shields.io/badge/npm-4.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [copy](#copy) | [base][base] |  |
| [copy.object](#copyobject) | [base][base] | copy.obj |
| [copy.array](#copyarray) | [base][base] | copy.arr \| copy.args |
| [copy.regexp](#copyregexp) | [base][base] | copy.re \| copy.regex |
| [copy.func](#copyfunc) | [base][base] | copy.fn \| copy.function |
| [copy.file](#copyfile) | [fs][fs] |  |
| [copy.directory](#copydirectory) | [fs][fs] | copy.dir |


## copy
Get a [copy](https://en.wikipedia.org/wiki/Cloning_(programming)) of any value. Note that for array values [vitals.slice](https://github.com/imaginate/vitals/wiki/vitals.slice) only copies the indexed properties while [vitals.copy](https://github.com/imaginate/vitals/wiki/vitals.copy) copies all of the properties.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.js)

**Params**<br>
  1. **val**  <i>` * `</i>
  2. **deep**  <i>` boolean= `</i>


**Returns**
<i>*</i>


## copy.object
[Clones](https://en.wikipedia.org/wiki/Cloning_(programming)) an object.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.object.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **deep**  <i>` boolean= `</i>


**Returns**
<i>!Object</i>


## copy.array
[Clones](https://en.wikipedia.org/wiki/Cloning_(programming)) an array. Note that [vitals.slice.array](https://github.com/imaginate/vitals/wiki/vitals.slice#slicearray) only copies the indexed properties while [vitals.copy.array](https://github.com/imaginate/vitals/wiki/vitals.copy#copyarray) copies all of the properties.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.array.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **deep**  <i>` boolean= `</i>


**Returns**
<i>!Array</i>


## copy.regexp
[Clones](https://en.wikipedia.org/wiki/Cloning_(programming)) a `RegExp`.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/copy/copy.regexp.js)

**Params**<br>
  1. **regex**  <i>` !RegExp `</i>
  2. **forceGlobal**  <i>` boolean= `</i>


**Returns**
<i>!RegExp</i>


## copy.func
[Clones](https://en.wikipedia.org/wiki/Cloning_(programming)) a function (i.e. creates a new function with all properties from the old function). Note that the copied function's [length property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length) will be set to `0`. Also note that `vitals.copy.function` is not valid in ES3 and some ES5 browser environments. Use `vitals.copy.func` for browser safety.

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

    Must be a valid filepath to a new or existing file, a valid dirpath to an existing directory, or a valid dirpath to a new directory noted by ending with `"/"`.
  3. **opts**  <i>` (boolean|Object)= `</i>

    A boolean value sets opts.buffer.
    - **opts.buffer**  <i>` boolean= `</i>

      default value: ` true `

       Use and return a buffer.
    - **opts.encoding**  <i>` string= `</i>

      default value: ` "utf8" `

       - Only applies if opts.buffer is `false`.
    - **opts.eol**  <i>` ?string= `</i>

      default value: ` "LF" `

       The end of line character to use when normalizing a string result. If opts.buffer is `true` or opts.eol is `null` no normalization is completed. Optional values:
        - `"LF"`
        - `"CR"`
        - `"CRLF"`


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

    Must be a valid dirpath to an existing directory or a valid dirpath to a new directory noted by ending with a `"/"`.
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

       Only applies if opts.buffer is `false`.
    - **opts.eol**  <i>` ?string= `</i>

      default value: ` "LF" `

       The end of line character to use when normalizing a string result. If opts.buffer is `true` or opts.eol is `null` no normalization is completed. Optional values:
        - `"LF"`
        - `"CR"`
        - `"CRLF"`


**Returns**
<i>!Array</i>

The filepaths copied to the dest.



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