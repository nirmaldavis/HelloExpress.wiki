Welcome to the HelloExpress wiki!

**Express** - Fast, unopinionated, minimalist web framework for Node.js

[https://expressjs.com/](https://expressjs.com/)

`$ npm install express --save`

```
var express = require('express');
var app = express();

app.get('/', function (req, res) {
   res.send('Hello World');
})

var server = app.listen(8081, function () {

  var host = server.address().address
  var port = server.address().port

  console.log("Example app listening at http://%s:%s", host, port)

})
```

[Nod JS Express Tutorial](http://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm)