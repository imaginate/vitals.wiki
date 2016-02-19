# vitals.run [![npm version](https://img.shields.io/badge/npm-4.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [run](#run) | [shell][shell] |  |


## run
A shortcut for [child_process.spawnSync](https://nodejs.org/api/child_process.html#child_process_child_process_spawnsync_command_args_options) that returns the stdout. Note that **vitals.run is considered unstable** as it does not yet have a test suite. It is also scheduled for a future rebuild. Use with caution and if possible help out by [contributing](https://github.com/imaginate/vitals/blob/master/CONTRIBUTING.md) some unit tests.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/run/run.js)

**Params**<br>
  1. **cmd**  <i>` string `</i>
  2. **opts**  <i>` Object= `</i>
    - **opts.eol**  <i>` ?string= `</i>

      default value: ` "LF" `

       The end of line character to use when normalizing the result. If opts.eol is `null` or opts.buffer is `true` and opts.eol is `undefined` no normalization is completed. Optional values:
        - `"LF"`
        - `"CR"`
        - `"CRLF"`
    - **opts.buffer**  <i>` boolean= `</i>

      default value: ` false `

       If `true` and stdout is a buffer the buffer is returned. Otherwise a string of stdout is returned.
    - **opts.catchExit**  <i>` boolean= `</i>

      default value: ` true `

       If process is exited with an error code an error is logged.
    - **opts.encoding**  <i>` string= `</i>

      default value: ` "utf8" `

       If opts.buffer is `true` and opts.encoding is `undefined` no encoding is set.
    - **opts.cwd**  <i>` string= `</i>
    - **opts.input**  <i>` (!Buffer|string)= `</i>
    - **opts.env**  <i>` !Object= `</i>
    - **opts.uid**  <i>` number= `</i>
    - **opts.gid**  <i>` number= `</i>
    - **opts.timeout**  <i>` number= `</i>
    - **opts.killSignal**  <i>` string= `</i>
    - **opts.maxBuffer**  <i>` number= `</i>


**Returns**
<i>(!Buffer|string)</i>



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