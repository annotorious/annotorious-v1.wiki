Plugins enable you to modify and extend Annotorious in all sorts of ways. Right now, the Plugin API is still under development, so not all things work just yet. But in general, you will be able to do things such as:

* __Modify or extend the annotation info-window popups__ (works already) __and the editor__ (will work
  soon - 50% complete). Example use cases could be: additional UI components for adding _tags_ to
  annotations, or the integration of a text formatter to render markdown- or HTML-formatted annotations.

* __Hook into the Annotorious event lifecycle__, e.g. intercept annotation 'save' and 'delete' events
  (will work soon - 50% complete). A typical use case for this would be to connect different types of
  storage backends, such as different flavours of REST backends or local storage.

* Add __additional selection tools and shape types__, such as freehand selection (not possible yet).

## Example 1: Hello World

This short example plugin adds an additional label to Annotorious' annotation popup bubble, which displays
a _Hello World_ message, and the number of characters of the annotation text.

    annotorious.plugin.HelloWorldPlugin = function(opt_config_options) { }

    annotorious.plugin.HelloWorldPlugin.prototype.initPlugin = function(anno) {
      // Add initialization code here, if needed (or just skip this method if not)
    }

    annotorious.plugin.HelloWorldPlugin.prototype.onPopupInit = function(popup) {
      // A Field can be an HTML string or a function(annotation) that returns a string
      popup.addField(function(annotation) { 
        return '<em>Hello World: ' + annotation.text.length + '</em>'
      });
    }

    // Add the plugin like so
    anno.addPlugin('HelloWorldPlugin', {});

## Example 2: The _Italic_ Plugin

This short example shows how you can modify the contents of the original popup (instead of adding an additional field). The plugin will render the contents in italic font. (Just for the sake of the example. Obviously there's an easier way to do this via CSS...)