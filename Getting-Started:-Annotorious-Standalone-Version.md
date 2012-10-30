# Getting Started: Annotorious Standalone Version

Release (or preview) packages for the latest versions of Annotorious are available in the [Downloads Section](/annotorious/annotorious/downloads). Be sure to pick the ZIP archive that has 'standalone' in the name. Unzip the contents of the package on your server, and link the Annotorious CSS and JavaScript source files into your page (see below).

Alternatively, you can also hot-link to the latest versions on our server:

[http://annotorious.github.com/latest/annotorious.min.js](http://annotorious.github.com/latest/annotorious.min.js)  
[http://annotorious.github.com/latest/annotorious.css](http://annotorious.github.com/latest/annotorious.css)

To set up the standalone version of annotorious you need to link the Annotorious CSS and JavaScript source files into your page, and designate which images should be made annotatable. Details below:

Step 1: __Include the library JavaScript__ file in the &lt;head&gt; of your HTML page

    <head>
      ...
      <script type="text/javascript" src="annotorious.min.js"></script>
      ...
    </head>

Step 2: __Include the library CSS stylesheet__ in the &lt;head&gt; of your HTML page

    <head>
      ...
      <link rel="stylesheet" type="text/css" href="css/annotorious.css" />
      <script type="text/javascript" src="yuma2.min.js"></script>
      ...
    </head>  

Step 3: __Mark the images to be annotatable__ using the 'annotatable' CSS class.

    <body>
      ...
      <img class="annotatable" src="myimage.jpg">
      ...
    </body>