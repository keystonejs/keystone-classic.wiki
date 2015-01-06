[**Home**](Home) > [**Knowledge Base**](Knowledge-Base) > **Adding keystone to existing Express app**

## How to add keystone to an existing Express app
The first thing you must decide is if you'd like to handle routing in keystone or the express app.
```
var express = require('express'),
    app = express(),
    keystone = require('keystone'),

    serve = require('serve-static'),
    favicon = require('serve-favicon'),
    body = require('body-parser'),
    cookieParse = require('cookie-parser');

keystone.connect(app);

app.set('port', process.env.PORT || 9000);
app.set('view engine', 'jade');
app.use(favicon(__dirname + '/public/images/favicon.ico'));
app.use(cookieParse());
app.use(body.urlencoded({ extended: true }));
app.use(body.json());

app.get('/', function(req, res, next) {
  res.send('hello world');
});

app.listen(app.get('port'));
```
move all previous express route declarations into `routes/index.js` (?)