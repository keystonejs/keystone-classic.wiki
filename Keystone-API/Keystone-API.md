[**Home**](Home) > **Keystone API**

###Keystone API
Begin by creating a new Keystone instance  
`var keystone = require('keystone');`  

The Keystone instance is a global object.  
You must call `.init()` or `.connect(mongoose)` in order to make use of the library.

* [Methods](#method-reference)
    * [.connect](#connectapp-mongoose)  
    * [.createItems](#createitemsdata-options-callback)  
    * [.expandPath](#expandpathpath)
    * [.get](#getkey)
    * [.getOrphanedLists](#getorphanedlists)
    * [.getPath](#getpathkey-defaultvalue)
    * [.importer](#importerrel__dirname)
    * [.init](#initoptions)
    * [.list](#listarg)
    * [.mount](#mountmountpath-parentapp-events)
    * [.options](#optionsoptions)
    * [.populateRelated](#populaterelateddocs-relationships-callback)
    * [.redirect](#redirect)
    * [.routes](#routesapp)
    * [.set](#setkey-value)
    * [.start](#startevents)
    * [.static](#staticapp)
    * [.wrapHTMLError](#wraphtmlerrortitle-error)  
* [Constructors](#constructor-reference)
    * [Email](#email)
    * [List](#list)
    * [Views](#view)



###Method Reference
The following is a list of methods available.

#### .connect([_app_, _mongoose_])
> *@param* **app** _{Express()}_ - _Optional_ Custom Express instance  
> *@param* **mongoose** _{Object}_ - _Optional_ Custom Mongoose instance  
> _@return_ **this** 
  

Set the **Mongoose** and/or **Express** instance for Keystone to use.  Order is not relevant.  
**Must** be called before `.init()`
```javascript
/* Express*/
var app = express(),
    keystone = require('keystone'),
    server,
    EventEmitter = require("events").EventEmitter;
	
var theEvents = new EventEmitter();

keystone.connect(app);

keystone.init({
    // config here
});

keystone.import('models');

theEvents.on('keystone ready',function() {
	var server = app.listen(3000);
	console.log('server started');
});

keystone.mount({
		onMount: function() {
        	theEvents.emit('keystone ready');
        }
});
```

```javascript
/* Mongoose and Express*/
var mongoose = require('mongoose'),
    app = express(),
    keystone = require('keystone');

mongoose.connect('localhost', 'dbname');

keystone.connect(mongoose,app);

keystone.init({
    // config here
});

keystone.import('models');

keystone.start();
```
```javascript
/* use without a webserver */
var mongoose = require('mongoose'),
    keystone = require('keystone');

keystone.connect(mongoose,app);

keystone.init({
    // config here
});

keystone.import('models');

mongoose.connect('localhost', 'dbname');

mongoose.connection.on('open', function() {
    // ready to do things, e.g.
    var User = keystone.list('User');
    new User.model().save();
});
```
___

#### .createItems(data[, _options_], callback)
> *@param* **data** _{Object}_  - Create item data  
> *@param* **options** _{Object}_  - _Optional_ Object of options  
> *@param* **callback** _{Function}_  - Callback function on done or error   
> _@return_ **callback** 

Keystone's `createItems` function is a simple but powerful way to populate your database with data.

It can be used to create [test fixtures](http://en.wikipedia.org/wiki/Test_fixture) or initialise your database with default content / users / etc.

There's also a shorthand syntax that can be used within update files; if you are using the `auto updates` feature, any file that exports a `create` object will automatically be wrapped and the data will be created.

`createItems` takes two passes at the data it is provided, first creating the items and retaining references by key (if provided) that can be used to populate relationships in the second pass. This makes it easy to create related data without asynchronous nesting (which for data creation sometimes ends up in knots).

The `data` argument should be an `Object` containing an `Array` for each `List` you want to populate. Each object in the array contains the data for a single item.

Each data property should match to a field path (or sub-field path) - all paths recognised by the `UpdateHandler` are usable.

A special property, `__ref`, can be set with a string value that is used to reference the item in relationships.

Relationship fields should contain either a string matching another item's `__ref` property, or (for `many: true` relationship fields) can contain an array of strings.

The `options` parameter can be used to override the default options.  
```javascript
var options = {
	verbose: false,
	strict: true
};
```
The `callback(err, stats)` function is passed the error (if there was one) and a stats object containing counts for each list of items that were created, and a special `message` property that can be parsed as Markdown or logged to the console.

```javascript
// This example demonstrates complete usage of keystone.createItems,
// and how to use its callback to log the message to the console.
 
function(done) {
	
	keystone.createItems({
		
		User: [{
			'name.full': 'Jed Watson',
			email: 'jed@keystonejs.com',
			password: 'admin',
			isAdmin: true,
			__ref: 'jed'
		}],
		
		PostCategory: [{
			name: 'Keystone JS',
			__ref: 'keystone'
		}, {
			name: 'Node.js',
			__ref: 'node'
		}],
		
		Post: [{
			title: 'A draft post',
			author: 'jed',
			'content.brief': 'This is an example draft post.',
			categories: ['keystone', 'node']
		}, {
			title: 'A published post',
			state: 'published',
			author: 'jed',
			publishedDate: '2014-04-12',
			'content.brief': 'This post has been published!',
			categories: 'node'
		}]
		
	}, function(err, stats) {
		stats && console.log(stats.message);
		done(err);
	});
 
}
```
```javascript
// This example demonstrates the shorthand syntax you can use to
// create items in a Keystone update script.
 
var keystone = require('keystone');
 
exports.create = {
	
	User: [{
		'name.full': 'Jed Watson',
		email: 'jed@keystonejs.com',
		password: 'admin',
		isAdmin: true,
		__ref: 'jed'
	}],
	
	PostCategory: [{
		name: 'Keystone JS',
		__ref: 'keystone'
	}, {
		name: 'Node.js',
		__ref: 'node'
	}],
	
	Post: [{
		title: 'A draft post',
		author: 'jed',
		'content.brief': 'This is an example draft post.',
		categories: ['keystone', 'node']
	}, {
		title: 'A published post',
		state: 'published',
		author: 'jed',
		publishedDate: '2014-04-12',
		'content.brief': 'This post has been published!',
		categories: 'node'
	}]
	
};
```

___


#### .expandPath(path)
> *@param* **key** _{String}_  - path  
> _@return_ **expandedPath** 

Expands a path to include moduleRoot if it is relative

```javascript
var path = keystone.expandPath(keystone.get('views'));
```
___

___

#### .get(key)
> *@param* **key** _{String}_  - Key of the option you want to retrieve  
> _@return_ **value** 

Get a Keystone option/value pair.

```javascript
var brand = keystone.get('brand');
// >> KeystoneJS
```

___

#### .getOrphanedLists()
> _@return_ **nav** 

Retrieves orphaned lists (those not in a nav section)

```javascript
var orphanLists = keystone.getOrphanedLists();
```
___

#### .getPath(key, defaultValue)
> *@param* **key** _{String}_  - Key of the option you want to retrieve  
> *@param* **defaultValue** _{String}_  - Default value if `key` is not a valid option   
> _@return_ **path** 

Gets an expanded path option, expanded to include moduleRoot if it is relative.  

```javascript
var path = keystone.getPath('views', 'templates/views');
```
___


#### .importer(rel__dirname)
> *@param* **rel__dirname** _{String}_  - path  
> _@return_ **imported** 

Import all .js Modules in given path

```javascript
var importRoutes = keystone.importer(__dirname);
 
var routes = {
    site: importRoutes('./site'),
    api: importRoutes('./api')
};
```
___


#### .init(options)

> *@param* **options** _{Object}_ - set the intital value of Keystone options    
> _@return_ **this** 

Initialize the Keystone options object.  See [Configuration Docs](http://keystonejs.com/docs/configuration/).

If a Mongoose or Express reference has not been created with `.connect()` they will be added.  
```javascript
keystone.init({
	'name': 'Keystone',
	'brand': 'KeystoneJS',
	'less': 'public',
	'static': 'public',
	'favicon': 'public/favicon.ico',
	'views': 'templates/views',
	'view engine': 'jade',
	'emails': 'templates/emails',
	'auto update': true,
	'session': true,
	'auth': true,
	'user model': 'User',
	'cookie secret': '=Hw1WfV6XlGW(w~K8=&5r%U2]EZ'
});
```
The minimum required to start a Keystone instance is the `cookie secret` option.
___

#### .list(arg)
> *@param* **arg** _{...String|Function}_  - current list key or new constructed List  
> _@return_ **list** 

Registers or retrieves a list.  Used by `List.register()` to register a newly constructed List with Keystone.   

```javascript
var User = keystone.list('User');

User.model.find().exec(function(docs,err) {

});
```  
**\*Note*** - To retrieve a list that may return `undefined` you should use `keystone.lists[key]`.  Using `.list()` will throw a `ReferenceError` if the arg is not a valid `List` or the `key` for a valid `List`  
___


#### .mount([_mountPath_, _parentApp_, _events_])
> *@param* **mountPath** _{String}_  - _Optional_ Folder to mount Keystone as a sub-app  
> *@param* **parentApp** _{Express()}_  - _Optional_ Express app  
> *@param* **events** _{...Function|Object}_  - _Optional_ Object with onMount event or Function to run once mounted  
> _@return_ **events.onMount()** 

You can use `.mount()` for custom Express setups.  **mountPath** is an optional path to mount Keystone under. **parentApp** will be your Express app.  The **events** parameter can be used to perform commands once Keystone has been mounted.  If **events** is a function it will get mapped to `{onMount: events}`. 



```javascript
/* Mount Keystone as a sub-app */

var app = express(),
    keystone = require('keystone'),
    server,
    theEvents = require("events").EventEmitter;
    
...
set up your Express app and Keystone

you must call keystone.connect(app,mongoose) or keystone.init()
...

theEvents.on('keystone ready',function() {
	var server = app.listen(3000);
	console.log('server started');
});

keystone.mount('/content', app, {
    onMount: function() {
    	//put your app's static content and error handling middleware here and start your server
       theEvents.emit('keystone ready');
    }
});
```

___

#### .options(options)
> *@param* **options** _{Object}_  - An **Object** of key/value pairs to add to options.  
> _@return_ **keystone._options** 

Set multiple Keystone option/value pair.

```javascript
keystone.options({test: value});
```
___

#### .populateRelated(docs, relationships, callback)
> *@param* **docs** _{Array}_  - Array of documents  
> *@param* **relationships** _{Array}_  - Array of ref paths to populate  
> *@param* **callback** _{Function}_  - Callback function on done or error   
> _@return_ **callback** 

Populate the related fields for an Array of docs.  
**\*Note*** - This is currently highly inefficient and should only be used in development, or for small data sets. There are lots of things that can be done to improve performance... later.

```javascript
keystone.populateRelated(docs,['owner','memberOf'],function() {
    // docs are populated
});
```
___

#### .redirect(...params)
> *@param* **params** _{...String|Object}_  - String or Object of redirects   
> _@return_ **callback events** 

Adds one or more redirections (urls that are redirected when no matching routes are found, before treating the request as a 404)

```javascript
keystone.redirect('/old-route', 'new-route');

keystone.redirect({
    '/old-route': 'new-route'
});
```
___

#### .routes(app)
> *@param* **app** _{Express()}_  - Express app instance  
> _@return_ **this** 

Adds bindings for the keystone routes

```javascript
var app = express();
app.use(...); // middlewareroutes, routes, etc. should come before keystone is mounted / started
keystone.routes(app);
```
___


#### .set(key, value)
> *@param* **key** _{String}_  - Key of the option you want to set  
> *@param* **value** _{...String|Object|Function|Array}_  - Can be any valid **Object** value   
> _@return_ **this** 

Set a Keystone option/value pair.

```javascript
keystone.set('mongo','mongodb://localhost/keystone');

keystone.set('custom key',{key1:'key1'});
```
___


#### .start([_events_])
> *@param* **events** _{...Function|Object}_  - Function or Object of events  
> _@return_ **callback events** 

Start the Keystone server.  You can work with the events in the example.

```javascript
keystone.start({
    onMount: function() {

    },
    onStart: function() {
    
    },
    onHttpServerCreated: function() {

    },
    onHttpsServerCreated: function() {

    }
});
```
___

#### .static(app)
> *@param* **app** _{Express()}_  - Express App  
> _@return_ **this** 

Adds bindings for keystone static resources.  
Can be included before other middleware (e.g. session management, logging, etc) for reduced overhead.

```javascript
var app = express();
keystone.static(app);
```
___

#### .wrapHTMLError(title, [_err_])
> *@param* **title** _{String}_  - Error title  
> *@param* **err** _{String}_  - _Optional_ Error message  
> _@return_ **html** 

Wraps an error in simple HTML to be sent as a response to the browser

```javascript
var html = keystone.wrapHTMLError('Credential Error','Please <a href="/keystone/signin">login</a> to view this page');
```
___

## Constructor Reference
The following classes are available to call

###Email
`new keystone.Email`

###List
`new keystone.List`

###View
`new keystone.View`

#### .on(on)
> *@param* **on** _{Function|Object|String}_  - Method to be executed in parallel to the `init`, `action` or `render` queue.  
> _@return_ **this**  

Adds a method (or array of methods) to be executed in parallel to the `init`, `action` or `render` queue.

```javascript
view.on(function() {
    var thing = true;
    return thing;
  },
  function(next) {
    console.log('thing is true!');
    next();
  }
);
```

#### .query(key, query, options)
> *@param* **key** _{Array}_  - Keys can be nested paths, containing objects will be created as required.  
> *@param* **query** _{Object}_  - Mongoose query  
> *@param* **options** _{Object}_  - Options  
> _@return_ **chain** - QueryCallbacks  

Queues a mongoose query for execution before the view is rendered. The results of the query are set in `locals[key]`. Keys can be nested paths, containing objects will be created as required. The third argument `then` can be a method to call after the query is completed like function(err, results, callback), or a `populatedRelated` definition (string or array).

```javascript
view.query('books', keystone.list('Book').model.find());
```

#### .render(renderFn, locals, callback)
> *@param* **renderFn** _{Function|String}_  - Render function  
> *@param* **locals** _{Object}_  - Locals  
> *@param* **callback** _{Function}_  - Render callback  
> _@return_ **undefined**  

Executes the current queue of init and action methods in series, and then executes the render function. If renderFn is a string, it is provided to `res.render`. It is expected that *most* init stacks require processing in series, but it is safe to execute actions in parallel. If there are several init methods that should be run in parallel, queue them as an array, e.g. `view.on('init', [first, second])`.

