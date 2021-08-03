# Installing and Running Javascript

For this lesson we will use the Web Browser to run our first programs. Our browser of choice shall be Chrome, as it uses the V8 engine. As a good option, we recommend use Firefox that uses the SpiderMonkey engine. Both are capable of precessing the latest version of ECMAScript. 

In the next lessons, we will use Node.js to run standalone programs.
You will need to install npm, a package manager, and the http-server npm module. 

In a Debian box installing Node.js can be done with apt

```bash
$ apt install -y nodejs
$ apt install -y npm
$ npm install -g http-server 
```

If you use Windows, macOS or other Linux distributions visit the download page below:

[https://nodejs.org/en/download/](https://nodejs.org/en/download/)

## Hello World

The first program we will try is the famous Hello World. Javascript code can be embedded in HTML, using the <script> tag.


Create a directory under your workspace named "Hello". Create the file index.html on this directory: 

```bash
$ mkdir Hello
$ cd Hello
$ gedit index.html
```

```html
<html>
<head><title>My first app</title></head>
<body>
<script>
document.write ("Hello World!");
</script>
</body>
</html>
```

See that the javascript code is placed between the script tags. Note the command document.write() accepts a text string and writes it in the current page.

If you try to load this file in the browser you will see the javascript will not run. Javascript codes only run if the HTML file is served via HTTP.

You may use any HTTP server you want, like Apache, NGINX, or another one.
For this lesson, we will use the simple node http-server. Go to the Hello directory and run the node server. Now you will be able to work on your script codes. 
 
```bash
$ http-server
```

Open your browser to navigate to your page served by Node.js.

## Video

This is a video showing how to do it. Enjoy!

[https://github.com/monsenhor/v8libs/blob/main/videos/hello.mp4](https://github.com/monsenhor/v8libs/blob/main/videos/hello.mp4)

