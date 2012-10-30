# Getting Started: Annotorious Standalone Version

Release (or preview) packages for the latest versions of Annotorious are available in the
[Downloads Section](/annotorious/annotorious/downloads). Be sure to pick a ZIP archive that has
'standalone' in the name. 

* Unzip the contents of the package on your server
* Link the __Annotorious CSS file__ into the &lt;head&gt; of your Web pages
* Link the __Annotorious JavaScript__ file into the &lt;head&gt; of your Web pages
* Designate which __images should be made annotatable__ using the pre-defined ``annotatable`` CSS class

Example:

    <html>
      <head>
        <link rel="stylesheet" type="text/css" href="css/annotorious.css" />
        <script type="text/javascript" src="annotorious.min.js"></script>
      </head>
      
      <body>
        <img src="example.jpg" class="annotatable" />
      </body>
    </html>


__Note:__ Instead of hosting the Annotorious source files yourself, you may also hot-link to the
latest versions on our server:

[http://annotorious.github.com/latest/annotorious.min.js](http://annotorious.github.com/latest/annotorious.min.js)  
[http://annotorious.github.com/latest/annotorious.css](http://annotorious.github.com/latest/annotorious.css)

