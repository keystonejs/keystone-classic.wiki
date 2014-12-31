<a name="top" />
[**Home**](Home) > [**Knowledge Base**](Knowledge-Base) > **Coding Standards**

<a name="testing" />
## Testing and Documentation

We are currently improving documentation and test coverage for Keystone, any help with this would be greatly appreciated.

Any additions or changes to functionality that has been documented should be accompanied by updates to the docs; these can be found in `/docs/content/pages`. You can preview the http://keystonejs.com website locally by running `node docs` from within the `/docs` folder. Actual build and publishing of the website to the `gh-pages` branch is managed by @JedWatson.

Before submitting a PR, please ensure the current test suite passes by running `gulp test`.

[Back to top](#top)

<a name="coding" />
## Coding Standards

Please see the editor and jshint settings for specific details:

- [editor config](https://github.com/JedWatson/keystone/blob/master/.editorconfig)
- [jshint options](https://github.com/JedWatson/keystone/blob/master/.jshintrc)

Generally, you should follow the [AirBNB Javascript Style Guide](https://github.com/airbnb/javascript), with the following exceptions or leniencies:

### Indentation

KeystoneJS uses tabs for indentation except in JSON, where 2 spaces should be used.

### Objects

Reserved words should generally be avoided as object property keys, except where required by Mongoose (e.g. the `default` option for `Schema` paths).

Property keys should not be quoted unless they are invalid syntax; the same goes for using object notation to access properties. For example:

```javascript
var obj = { x: 1 };
console.log(obj.x);

var obj = { 'some-property': 1 };
console.log(obj['some-property']);
```

### Strings

Generally use single quotes. Double quotes may be used if it has a significantly positive impact on code readability (e.g. excessive escaping of single quotes required).

Strings longer than 80 characters should be written across multiple lines using string concatenation, unless using longer strings has a significantly positive impact on code readability.

### Closure References to `this`

Use `.bind(this)` to avoid closure references to `this` when it makes code more readable (small blocks).

When it's clearer to create a closure reference (e.g. larger blocks of code, or more than one level of binding required) use either `self` or a descriptive variable name (e.g. `field`) when `self` could be misinterpreted.

[Back to top](#top)

<a name="admin" />
## Admin UI Front-end

_We're currently rewriting the Front-end in React, which will introduce new standards, which will be documented when they stabilise. In the meantime, please do your best to follow the existing code!_

When working in the front end of the Admin UI, it uses Bootstrap 3.x, jQuery and Underscore with Jade for templating.

Class names and IDs should generally be dashed.

In Jade, class names go last. There is some inconsistency as unspecified elements default to `div` tags, however this shorthand should only be used if no other options are specified.

e.g.

```jade
input(name='myinput').field
.note Field Note
div(data-id='div1').my-class
```

[Back to top](#top)