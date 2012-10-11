# Annotator Plugin

To use this tool as an Annotator plugin, link the yuma2.css stylesheet into the `` <head>`` of your HTML page.

    <link rel="stylesheet" type="text/css" href="yuma2.css" />

Include the yuma2.plugin.min.js script at the end of the document ``<body>``. Set up the annotator as usual, and add the Yuma Plugin by calling ``.annotator('addPlugin', 'YumaImagePlugin')``. Example:

    <script type="text/javascript" src="yuma2.min.js"></script>
    <script>
      $(document.body).annotator().annotator('addPlugin', 'YumaImagePlugin');
    </script>