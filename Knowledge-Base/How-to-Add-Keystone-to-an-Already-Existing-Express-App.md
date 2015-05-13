[**Home**](Home) > [**Knowledge Base**](Knowledge-Base) > **Adding keystone to existing Express app**

## How to add keystone to an existing Express app

The idea here is to minimally add keystone to your app. This gives you an admin panel at '/keystone' and models(called lists in keystone). With this in place you can use keystone.list to access your data.

```Javascript
var express = require('express'),
    app = express(),
    keystone = require('keystone'),
    session = require('express-session'),
    flash = require('connect-flash'),
    serve = require('serve-static'),
    favicon = require('serve-favicon'),
    body = require('body-parser'),
    mongoose = require('mongoose'),
    cookieParse = require('cookie-parser'),
    multer = require('multer');

app.set('port', process.env.PORT || 9000);
app.set('view engine', 'jade');
app.use(favicon(__dirname + '/public/images/favicon.ico'));
app.use(cookieParse());
app.use(body.urlencoded({ extended: true }));
app.use(body.json());
app.use(multer());

//Session and flash are required by keystone
app.use(flash());
app.use(session({
  secret: 'Keystone is the best!',
  resave: false,
  saveUninitialized: true
}));

keystone.app = app;
keystone.mongoose = mongoose;
keystone.init({
  'user model': 'User',
  'mongo': 'mongodb://myAwesomeMongoHost.com/keystone',
  'session': true
});

// Let keystone know where your models are defined. Here we have it at the `/models`
keystone.import('models');
// Set keystone's to serve it's own public files. for instance, its logo's and stylesheets
keystone.static(app);
// NOTE: the above is deprecated and will be removed in `0.4.0` please use the following
app.use('/keystone', keystone.adminApp.staticRouter);


// ### NOTE
// current keystone (0.3.8) has a change that breaks the above. This should be fixed in the next iteration. In the
// meantime use this hack: `app.use('/keystone', require('keystone/admin/app/static'));`


// Set keystone routes for the admin panel, located at '/keystone'
keystone.routes(app);

// Initialize keystone's connection the database
mongoose.connect(keystone.get('mongo'));

// Create a handler for DB connection errors
mongoose.connect.on('error', handleDbErrorsFunc);

// optional: add [update script capabilities](http://keystonejs.com/docs/configuration/#updates). 
mongoose.connect.on('open', function() {
    console.log('auto updating');
    keystone.applyUpdates(function(err) {
      console.log('auto update complete with ' + (err && err.message || 'no error'));
    });
});

// Serve your static assets
app.use(serve('./public'));

// This is where your normal routes and files are handled
app.get('/', function(req, res, next) {
  res.send('hello world');
});

// Start your express server
app.listen(app.get('port'));
```