# vitals [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)
### Give Your JS Life
_vitals_ is a foundational JavaScript library designed to replace all native string, object and array methods with just 16 [base methods][base]. It will improve your project's **readability**, **stability** and **performance**. It fixes core JS issues such as [+ overloading](http://www.crockford.com/javascript/javascript.html) and [unequal equality](http://whydoesitsuck.com/why-does-javascript-suck/). Its additional methods will also allow you to more efficiently utilize [immutability](https://en.wikipedia.org/wiki/Immutable_object), [strong typing](https://en.wikipedia.org/wiki/Strong_and_weak_typing), and [node.js](https://nodejs.org) interactions with the [file system](https://en.wikipedia.org/wiki/File_system) or [shell](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_interpreter). Built with **simplicity** _vitals_ hopes to inspire you to use [functional JavaScript](https://medium.com/javascript-scene/the-two-pillars-of-javascript-pt-2-functional-programming-a63aa53a41a4) as the bedrock for all of your projects!


## API
| Base Methods   | Strict Methods   | File System Methods | Shell Methods |
| :------------: | :--------------: | :-----------------: | :-----------: |
| bind*          | [amend][amend]   | [copy][copy]        | [run][run]    |
| [copy][copy]   | cap*             | cut*                |               |
| [cut][cut]     | [create][create] | [get][get]          |               |
| [each][each]   | [freeze][freeze] | [to][to]            |               |
| [fill][fill]   | [seal][seal]     |                     |               |
| [fuse][fuse]   |                  |                     |               |
| [get][get]     |                  |                     |               |
| [has][has]     |                  |                     |               |
| [is][is]       |                  |                     |               |
| [remap][remap] |                  |                     |               |
| [roll][roll]   |                  |                     |               |
| [same][same]   |                  |                     |               |
| [slice][slice] |                  |                     |               |
| [to][to]       |                  |                     |               |
| trim*          |                  |                     |               |
| [until][until] |                  |                     |               |
\* Scheduled for future release.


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