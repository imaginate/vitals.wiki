# vitals [![npm version](https://img.shields.io/badge/npm-3.0.0-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)
### Give Your JS Life
_vitals_ is a foundational JavaScript library designed to replace all native string, object, and array methods (plus fix [poorly designed syntax](http://www.crockford.com/javascript/javascript.html)) with just 15 [base methods][base]. It will improve your project's **readability**, **stability**, and **performance**. Its additional methods allow you to more efficiently utilize [immutability](https://en.wikipedia.org/wiki/Immutable_object), [strong typing](https://en.wikipedia.org/wiki/Strong_and_weak_typing), and [node.js](https://nodejs.org) interactions with the [file system](https://en.wikipedia.org/wiki/File_system) or [shell](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_interpreter). Built with **simplicity** in mind _vitals_ hopes to inspire you to use [functional JavaScript](https://medium.com/javascript-scene/the-two-pillars-of-javascript-pt-2-functional-programming-a63aa53a41a4) in all of your projects!


## API
| [Base Methods][base] | [Strict Methods][strict] | [File System][fs] | [Shell Methods][shell] |
| :------------------: | :----------------------: | :---------------: | :--------------------: |
| [copy][copy]         | [amend][amend]           | [copy][copy]      | [run][run]             |
| [cut][cut]           | cap*                     | [cut][cut]        |                        |
| [each][each]         | [create][create]         | [get][get]        |                        |
| [fill][fill]         | [freeze][freeze]         | [to][to]          |                        |
| [fuse][fuse]         | [seal][seal]             |                   |                        |
| [get][get]           |                          |                   |                        |
| [has][has]           |                          |                   |                        |
| [is][is]             |                          |                   |                        |
| [remap][remap]       |                          |                   |                        |
| [roll][roll]         |                          |                   |                        |
| [same][same]         |                          |                   |                        |
| [slice][slice]       |                          |                   |                        |
| [to][to]             |                          |                   |                        |
| [trim][trim]         |                          |                   |                        |
| [until][until]       |                          |                   |                        |
\* Scheduled for future release.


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