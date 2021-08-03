# The Client-Server Model

The client-server model is a distributed application structure that partitions tasks or workloads between the providers of a resource or service, called servers, and service requesters, called clients. Often clients and servers communicate over a computer network on separate hardware, but both client and server may reside in the same system. A server host runs one or more server programs, which share their resources with clients. A client usually does not share any of its resources, but it requests content or service from a server. Clients, therefore, initiate communication sessions with servers, which await incoming requests. Examples of computer applications that use the client-server model are email, network printing, and the World Wide Web.

Originally JavaScript was made to run on the client-side, in the Web Browser, embedded in the HTML code. The HTTP protocol, used by all Web Browsers and Web Servers, does not permit persistent communication. The process can be resumed as:

```
Client                     Server

Call for a page   ----->   Prepare the page

Receive the page  <-----   Serve the page and cut the connection
```

To process data exchanged between the Client and the Server under HTTP, it's necessary to use the Common Gateway Interface protocol (CGI), consisting of environment variables. The client request method can be, normally, Post, which hidden the Data, or Get, which sends the query variables in the very URL.

## HTTP methods

The most used HTTP methods are __GET__ and __POST__. 
The __GET__ request sends the environment variable in a visible, simple way, using the page URL.

## The GET method

In this example, we use two core Node.js modules: __http__ and __url__.  

```javascript
const http = require('http')
const url = require('url')

const PORT = 3000

console.log("Server listening at http://127.0.0.1:"+PORT)

http.createServer(function (req, res) {
  const queryObject = url.parse(req.url,true).query;
  var html_code = '<h3>Hello World!</h3>'
  if (queryObject.name){
     html_code = '<h3>Helllo, '+queryObject.name+'!</h3>'
  }
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.write(html_code);
  res.end();
}).listen(PORT);
```

Run this server

```bash
$ node server.js
```

Now open the URL [http://127.0.0.1:3000?var1=foo&var2=bar](http://127.0.0.1:3000?var1=foo&var2=bar)
The browser will show the _Hello World!_ message

If you use a URL with the var _name_ it will show it

[http://127.0.0.1:3000?var1=foo&var2=bar&name=your_name_here](http://127.0.0.1:3000?var1=foo&var2=bar&name=your_name_here)

This example can be seen at [get request example](http://127.0.0.1:3000?var1=foo&var2=bar&name=your_name_here)


