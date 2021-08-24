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