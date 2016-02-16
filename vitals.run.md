# vitals.undefined [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [run](#run) | [shell][shell] |  |


## run
A shortcut for [child_process.spawnSync](https://nodejs.org/api/child_process.html#child_process_child_process_spawnsync_command_args_options) that returns the stdout.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/run/run.js)

**Params**<br>
  1. **cmd**  <i>` string `</i>
  2. **opts**  <i>` Object= `</i>
    - **opts.eol**  <i>` ?string= `</i>

      default value: ` "LF" `

       The end of line character to use when normalizing the result. If opts.eol is null or opts.buffer is true and opts.eol is undefined no normalization is completed. Optional values: ` "LF", "CR", "CRLF" `
    - **opts.buffer**  <i>` boolean= `</i>

      default value: ` false `

       If true and stdout is a buffer the buffer is returned. Otherwise a string of stdout is returned.
    - **opts.catchExit**  <i>` boolean= `</i>

      default value: ` true `

       If process is exited with an error code an error is logged.
    - **opts.encoding**  <i>` string= `</i>

      default value: ` "utf8" `

       If opts.buffer is true and opts.encoding is undefined no encoding is set.
    - **opts.cwd**  <i>` string= `</i>
    - **opts.input**  <i>` (string|!Buffer)= `</i>
    - **opts.env**  <i>` !Object= `</i>
    - **opts.uid**  <i>` number= `</i>
    - **opts.gid**  <i>` number= `</i>
    - **opts.timeout**  <i>` number= `</i>
    - **opts.killSignal**  <i>` string= `</i>
    - **opts.maxBuffer**  <i>` number= `</i>


**Returns**
<i>(string|!Buffer)</i>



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