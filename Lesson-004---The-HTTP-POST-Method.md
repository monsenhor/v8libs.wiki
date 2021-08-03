# The HTTP POST Method

As we saw in the previous lesson __Client-Server Model__, The HTTP Protocol can use a POST method to transmit data from the client to the server.

Different than the GET method that uses variables in the URL to request a response, using POST will be possible to hide the data.

It still uses the Common Gateway Interface protocol (CGI), being possible for the server to access the values of the variables in a similar way.

The POST method must be defined in the HTML form tag. Bellow the file __index.html__:

```html
<html>
<head>
<title>My first Form</title>
</head>
<body>
<form method="POST" action="http://127.0.0.1:3000/process_form">
   <p>What is your name?</p>
   <input type="hidden" value="test_post">
   <input type="text" name="username">
   <p>What is your email?</p>
   <input type="text" name="email">
   <br><input type="submit" value="Send it!">
</form>
</body>
</html>
```

In this example we need to create two routes, so the server will present the HTML code above in the root address and process the data after the user fills the form, serving the address __process_form__.

Bellow the file __server.js__:

```javascript
const http = require('http')
const qs = require('querystring')
const fs = require('fs')

const PORT = 3000

console.log("Server listening at http://127.0.0.1:"+PORT)

http.createServer(function (req, res) {
  let html_code = '<h3>My first form processing.</h3>'
  let body = ''
  if(req.method === 'POST' && req.url === '/process_form') {
     req.on('data', (data) => {
            body += data;
     });
     req.on('end', () => {
       let p = qs.parse(body);
       html_code += "<p>Welcome "+p.username+"! Your email is "+p.email+"</p>"
       console.log(html_code)
       console.log(p)
       res.writeHead(200, {'Content-Type': 'text/html'});
       res.write(html_code);
       res.end();       
     }) 
  } else {
    res.writeHead(200, {'Content-Type': 'text/html'});
    fs.readFile(__dirname + "/index.html", (err,data) => {
      res.end(data);
    })
  }
}).listen(PORT);
``` 

Note that we needed to use 3 core libraries: __http_, to implement the server, __querystring__, to process the variables, and __fs__ to load and stream the file __index.html__. 

The server can be started in the same way:

```bash
$ node server.js
```

Now open the URL [http://127.0.0.1:3000](http://127.0.0.1:3000), and fill the form.

This example can be seen at [post request example](https://github.com/monsenhor/v8libs/tree/main/post_request)
