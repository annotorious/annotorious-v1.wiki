# Getting Started - Standalone Version

Release packages for the latest versions of Annotorious are available in the
[Downloads Section](/annotorious/annotorious/downloads). Be sure to pick a ZIP archive that has
_standalone_ in the name. 

## How Do I Add Annotorious to My Web Page?

* Unzip the contents of the package on your server
* Link the __Annotorious CSS file__ into the &lt;head&gt; of your Web pages
* Link the __Annotorious JavaScript__ file into the &lt;head&gt; of your Web pages

Example:

    <head>
      <link rel="stylesheet" type="text/css" href="css/annotorious.css" />
      <script type="text/javascript" src="annotorious.min.js"></script>
    </head>

## How Do I Enable Annotation for an Image on My Page?

Once you have linked Annotorious into your Web page, you need to tell it which images should be annotatable.
There are two ways you can do this:

__Option 1.__ Add a CSS class called ``annotatable`` to the image. This is the easiest way to add annotation functionality, and I'd always recommend using this approach unless your page loads images dynamically via JavaScript, after the page has loaded.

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

__Option 2:__ Annotation-enable your images via JavaScript, using ``anno.makeAnnotatable(img);`` You can use
this approach if your page loads images dynamically via JavaScript.

Example:

    <html>
      <head>
        <link rel="stylesheet" type="text/css" href="css/annotorious.css" />
        <script type="text/javascript" src="annotorious.min.js"></script>
        <script>
          function init() {
            anno.makeAnnotatable(document.getElementById('myImage')); 
          }
        </script>
      </head>      
      <body onload="init();">
        <img src="example.jpg" id="myImage" />
      </body>
    </html>

## How Do I Enable Annotation for an OpenLayers-Based Web Map?

The Annotorious OpenLayers module is still under development. Watch this space!

## Linking to the Latest Annotorious Build

__Note:__ Instead of hosting the Annotorious source files yourself, you may also hot-link to the
latest versions on the Annotorious site:

[http://annotorious.github.com/latest/annotorious.min.js](http://annotorious.github.com/latest/annotorious.min.js)  
[http://annotorious.github.com/latest/annotorious.css](http://annotorious.github.com/latest/annotorious.css)