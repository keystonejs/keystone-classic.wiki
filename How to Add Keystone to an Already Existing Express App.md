[**Home**](Home) > [**Knowledge Base**](Knowledge-Base) > **Adding keystone to existing Express app**

## How to add keystone to an existing Express app

The idea here is to minimally add keystone to your app. This gives you an admin panel at '/keystone' and models(called lists in keystone). With this in place you can use keystone.list to access your data.

```
var express = require('express'),
    app = express(),
    keystone = require('keystone'),

    session = require('express-session'),
    flash = require('connect-flash'),
    serve = require('serve-static'),
    favicon = require('serve-favicon'),
    body = require('body-parser'),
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

//NOTE: the connect method is set to be deprecated in favor of keystone.set method
keystone.connect(app);

keystone.init({
  'user model': 'User',
  'mongo': 'mongodb://myAwesomeMongoHost.com/keystone',
  'session': true
});

// Let keystone know where your models are defined. Here we have it at the `/models`
keystone.import('models');
// Set keystone's to serve it's own public files. for instance, its logo's and stylesheets
keystone.static(app);
// Set keystone routes for the admin panel, located at '/keystone'
keystone.routes(app);

// Initialize keystone's connection the database
keystone.mongoose.connect(keystone.get('mongo'));

// Create a handler for DB connection errors
keystone.mongoose.connect.on('error', handleDbErrorsFunc);

// Serve your static assets
app.use(serve('./public'));

// This is where your normal routes and files are handled
app.get('/', function(req, res, next) {
  res.send('hello world');
});

// Start your express server
app.listen(app.get('port'));
```