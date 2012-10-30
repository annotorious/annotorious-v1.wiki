# Getting Started: Annotorious Standalone Version

Release (or preview) packages for the latest versions of Annotorious are available in the [Downloads Section](/annotorious/annotorious/downloads). Be sure to pick the ZIP archive that has 'standalone' in the name. Unzip the contents of the package on your server, and link the Annotorious source files into your page (details below).

Alternatively, you can hot-link to the latest versions on our server:

[http://annotorious.github.com/latest/annotorious.min.js](http://annotorious.github.com/latest/annotorious.min.js)  
[http://annotorious.github.com/latest/annotorious.css](http://annotorious.github.com/latest/annotorious.css)

To set up Annotorious on your own Website, you need to __link the Annotorious JavaScript and CSS files into the &lt;head&gt; of your Web pages__, and __designate which images should be made annotatable__ using a pre-defined ´´annotatable´´ CSS class. See the HTML snippet below for an example:

    <html>
      <head>
        <link rel="stylesheet" type="text/css" href="css/annotorious.css" />
        <script type="text/javascript" src="annotorious.min.js"></script>
      </head>
      
      <body>
        <img src="example.jpg" class="annotatable" />
      </body>
    </html>
