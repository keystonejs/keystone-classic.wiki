- [editor config](https://github.com/JedWatson/keystone/blob/master/.editorconfig)
- [jshint options](https://github.com/JedWatson/keystone/blob/master/.jshintrc)

## Coding Standards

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

## Admin UI Front-end

When working in the front end of the Admin UI, it uses Bootstrap 3.x, jQuery and Underscore with Jade for templating.

Class names and IDs should generally be dashed.

In Jade, class names go last. There is some inconsistency as unspecified elements default to `div` tags, however this shorthand should only be used if no other options are specified.

e.g.

```jade
input(name='myinput').field
.note Field Note
div(data-id='div1').my-class
```
