# JavaScript API

Annotorious provides a JavaScript API you can use to get, add or remove annotations, and hook into the Annotorious event lifecycle. All functionality is exposed via the global _anno_ object. The _anno_ object has the following methods

* _anno.addAnnotation(annotation)_
* _anno.addHandler(type, handler)_
* _anno.addPlugin(pluginName, opt_config_options)_
* _anno.getAnnotations(opt_image_src)_
* _anno.makeAnnotatable(item)_
* _anno.removeAnnotation(annotation)_

## anno.addAnnotation(annotation)

Adds an annotation. Create your annotation as an object literal, according to the following example:

    var myAnnotation = {
      /** The URL of the image where the annotation should go **/
      src : 'http://www.example.com/myimage.jpg',
     
      /** The annotation text **/
      text : 'My annotation',
     
      /** The annotation shape **/
      shapes : [{
        /** The shape type **/
        type : 'Rectangle',
 
        /** 'pixel' is currently the only supported unit type **/
        units: 'pixel',
       
        /** The shape geometry **/
        geometry : { x : 10, y: 10, width : 40, height: 60 }
     }]

## anno.addHandler(type, handler)

Adds an event handler function. Code example:

    // Logs newly-created annotations to the console
    anno.addHandler('onAnnotationCreated', function(annotation) {
      console.log(annotation.text);
    });

Annotorious issues the following events:

* _onMouseOverItem(event)_ - fired when the mouse enters an annotatable item
* _onMouseOutOfItem(event)_ - fired when the mouse leaves an annotatable item
* _onMouseOverAnnotation(event)_ - fired when the mouse enters an annotation
* _onMouseOutOfAnnotation(event)_ - fired when the mouse leaves an annotation
* _onSelectionStarted(event)_ - fired when the user starts a selection
* _onSelectionCanceled(event)_ - fired when the user cancels a selection (not available on all selection tools)
* _onSelectionCompleted(event)_ - fired when the user completes a selection
* _onSelectionChanged(event)_ - fired when the user changed a selection
* _beforePopupHide(popup)_ - fired just before the annotation info popup window hides
* _onAnnotationRemoved(annotation)_ - fired when an annotation is removed from an imgae
* _onAnnotationCreated(annotation)_ - fired when an annotation was created

## anno.addPlugin(pluginName, opt_config_options)

Registers a plugin. For more information, see the [Plugins Wiki page](/annotorious/annotorious/wiki/Plugins).

## anno.getAnnotations(opt_image_src)

Returns the current annotations. ``opt_image_src`` is optional. If omitted, the method call will return all annotations, on all annotatable items on the page. If set to a specific item URL, only the annotations on that item will be returned.

## anno.makeAnnotatable(item)

Makes an item on the screen annotatable (if there is a module available supporting the item format). You can
use this method as an alternative to CSS-based activation. It works just the same way, and is simply there for convenience, and to prepare for (future) item formats that technically don't support CSS-based activation (such as Web maps).

## anno.removeAnnotation(annotation)
 
Removes an annotation from the page.
