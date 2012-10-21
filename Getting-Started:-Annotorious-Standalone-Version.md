# Getting Started: Annotorious Standalone Version

TODO: link to latest download package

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
