* Example of a server.js when using EJS

```
var express = require('express');
var bodyParser = require('body-parser');
var cors = require('cors');
var path = require('path');

var app = express();

app.use(bodyParser());
app.use(cors());

app.set('views', path.join(_dirname,'views'));
app.set('view engine', 'ejs');

app.get('/', function(req, res) {
   response.render('index');
});

app.listen(8000, function() {
   console.log("heard on 8000");
});