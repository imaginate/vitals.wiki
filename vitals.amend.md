# vitals.amend [![npm version](https://img.shields.io/badge/npm-3.0.0--beta.1-brightgreen.svg?style=flat)](https://www.npmjs.com/package/node-vitals)

| Method | Section | Alias |
| :----- | :------ | :---- |
| [amend](#amend) | [strict][strict] |  |
| [amend.config](#amendconfig) | [strict][strict] |  |
| [amend.property](#amendproperty) | [strict][strict] | amend.prop |
| [amend.property.config](#amendpropertyconfig) | [strict][strict] | amend.prop.config |
| [amend.properties](#amendproperties) | [strict][strict] | amend.props |
| [amend.properties.config](#amendpropertiesconfig) | [strict][strict] | amend.props.config |


## amend
A shortcut for [Object.defineProperties](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperties) that includes easier value assignment, strong type assignment, and more flexible default descriptor options.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/amend/amend.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **props**  <i>` !(Object<string, *>|Array<string>|string) `</i>

    The details for the props param are as follows (per props type):
      - object: Must be `propName => propVal` or `propName => propDescriptor`.
      - array:  An array of key names to define.
      - string: Converted to an array of key names using one of the following values as the separator (values listed in order of rank):
        - `", "`
        - `","`
        - `"|"`
        - `" "`
  3. **val**  <i>` *= `</i>

    Only use (and required) if an array or string of keys is given for the props param. This param defines the value assigned for all keys regardless of descriptor type.
  4. **descriptor**  <i>` !Object= `</i>

    default value: ` { writable: true, enumerable: true, configurable: true } `

     The default descriptor values for each prop.
  5. **strongType**  <i>` string= `</i>

    If defined all new properties are assigned an accessor descriptor (unless assigned a data descriptor in the props param) that includes a setter (unless assigned a setter in the props param) that throws an error if the new property value fails a [vitals.is](https://github.com/imaginate/vitals/wiki/vitals.is) type test. The setter is as follows:

    ```javascript
    prop.set = function set(newVal) {
      if ( !vitals.is(strongType, newVal) ) throw new TypeError("...");
      value = newVal;
    };
    ```

  6. **setter**  <i>` function(*, *): *= `</i>

    If defined all new properties are assigned an accessor descriptor (unless assigned a data descriptor in the props param) that includes a setter (unless assigned a setter in the props param) that sets the property to the value returned by this setter. Note that this setter function will receive two params, the new value and the current value. Also note that if the strongType param is defined this setter will not get called until the new value passes the type test.

    ```javascript
    prop.set = function set(newVal) {
      if ( !vitals.is(strongType, newVal) ) throw new TypeError("...");
      value = setter(newVal, value);
    };
    ```



**Returns**
<i>!Object</i>


## amend.config
A shortcut for [Object.defineProperties](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperties) that only updates the descriptors of existing properties.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/amend/amend.config.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **props**  <i>` !(Object<string, !Object>|Array<string>|string) `</i>

    Details for the props param are as follows (per props type):
      - object: Must be `propName => propDescriptor` pairs.
      - array:  An array of key names to update.
      - string: Converted to an array of key names using one of the following values as the separator (values listed in order of rank):
        - `", "`
        - `","`
        - `"|"`
        - `" "`
  3. **descriptor**  <i>` !Object= `</i>

    Only use (and required) if an array or string of keys is given for the props param.


**Returns**
<i>!Object</i>


## amend.property
A shortcut for [Object.defineProperty](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty).

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/amend/amend.property.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **key**  <i>` string `</i>
  3. **val**  <i>` *= `</i>

    A val is required if a descriptor is not supplied.
  4. **descriptor**  <i>` !Object= `</i>

    default value: ` { writable: true, enumerable: true, configurable: true } `
  5. **strongType**  <i>` string= `</i>

    If defined the new property is assigned an accessor descriptor that includes a setter that throws an error if the new property value fails a [vitals.is](https://github.com/imaginate/vitals/wiki/vitals.is) type test. The setter is as follows:

    ```javascript
    prop.set = function set(newVal) {
      if ( !vitals.is(strongType, newVal) ) throw new TypeError("...");
      value = newVal;
    };
    ```

  6. **setter**  <i>` function(*, *): *= `</i>

    If defined the new property is assigned an accessor descriptor that includes a setter that sets the property to the value returned by this setter method. The setter method will receive two params, the new value and the current value. If a strongType is defined this setter will not get called until the new value passes the type test.

    ```javascript
    prop.set = function set(newVal) {
      if ( !vitals.is(strongType, newVal) ) throw new TypeError("...");
      value = setter(newVal, value);
    };
    ```



**Returns**
<i>!Object</i>


## amend.property.config
A shortcut for [Object.defineProperty](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty) that only updates the descriptor of an existing property.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/amend/amend.property.config.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **key**  <i>` string `</i>
  3. **descriptor**  <i>` !Object `</i>


**Returns**
<i>!Object</i>


## amend.properties
A shortcut for [Object.defineProperties](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperties) that includes easier value assignment, strong type assignment, and more flexible default descriptor options.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/amend/amend.properties.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **props**  <i>` !(Object<string, *>|Array<string>|string) `</i>

    The details for the props param are as follows (per props type):
      - object: Must be `propName => propVal` or `propName => propDescriptor`.
      - array:  An array of key names to define.
      - string: Converted to an array of key names using one of the following values as the separator (values listed in order of rank):
        - `", "`
        - `","`
        - `"|"`
        - `" "`
  3. **val**  <i>` *= `</i>

    Only use (and required) if an array or string of keys is given for the props param. This param defines the value assigned for all keys regardless of descriptor type.
  4. **descriptor**  <i>` !Object= `</i>

    default value: ` { writable: true, enumerable: true, configurable: true } `

     The default descriptor values for each prop.
  5. **strongType**  <i>` string= `</i>

    If defined all new properties are assigned an accessor descriptor (unless assigned a data descriptor in the props param) that includes a setter (unless assigned a setter in the props param) that throws an error if the new property value fails a [vitals.is](https://github.com/imaginate/vitals/wiki/vitals.is) type test. The setter is as follows:

    ```javascript
    prop.set = function set(newVal) {
      if ( !vitals.is(strongType, newVal) ) throw new TypeError("...");
      value = newVal;
    };
    ```

  6. **setter**  <i>` function(*, *): *= `</i>

    If defined all new properties are assigned an accessor descriptor (unless assigned a data descriptor in the props param) that includes a setter (unless assigned a setter in the props param) that sets the property to the value returned by this setter. Note that this setter function will receive two params, the new value and the current value. Also note that if the strongType param is defined this setter will not get called until the new value passes the type test.

    ```javascript
    prop.set = function set(newVal) {
      if ( !vitals.is(strongType, newVal) ) throw new TypeError("...");
      value = setter(newVal, value);
    };
    ```



**Returns**
<i>!Object</i>


## amend.properties.config
A shortcut for [Object.defineProperties](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperties) that only updates the descriptors of existing properties.

[Examples](https://github.com/imaginate/vitals/blob/master/test/methods/amend/amend.properties.config.js)

**Params**<br>
  1. **obj**  <i>` !Object `</i>
  2. **props**  <i>` !(Object<string, !Object>|Array<string>|string) `</i>

    Details for the props param are as follows (per props type):
      - object: Must be `propName => propDescriptor` pairs.
      - array:  An array of key names to update.
      - string: Converted to an array of key names using one of the following values as the separator (values listed in order of rank):
        - `", "`
        - `","`
        - `"|"`
        - `" "`
  3. **descriptor**  <i>` !Object= `</i>

    Only use (and required) if an array or string of keys is given for the props param.


**Returns**
<i>!Object</i>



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