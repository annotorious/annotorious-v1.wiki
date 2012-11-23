# JavaScript API

Annotorious provides a JavaScript API you can use to get, add or remove annotations, and hook into the Annotorious event lifecycle. All functionality is exposed via the global _anno_ object. The _anno_ object has the following methods

* _anno.getAnnotations(opt_image_src)_
* _anno.addAnnotation(annotation)_
* _anno.removeAnnotation(annotation)_
* _anno.addHandler(type, handler)_

## anno.getAnnotations(opt_image_src)

Returns the current annotations. ``opt_image_src`` is optional. If omitted, the method call will return all annotations, on all annotatable elements on the page. If set to a specific image URL, only the annotations on that image will be returned.

## anno.addAnnotation(annotation)

Adds an annotation. Create your annotation as an object literal, according to the following example:

    var myAnnotation = {
      /** The URL of the image where the annotation should go **/
      src : 'http://www.example.com/myimage.jpg',
     
      /** The annotation text **/
      text : 'My annotation',
     
      /** The annotation shape **/
      shape : {
        /** The shape type **/
        type : 'Rectangle',
       
        /** The shape geometry **/
        geometry : { x : 10, y: 10, width : 40, height: 60 }
     }
   
## anno.removeAnnotation(annotation)
 
Removes an annotation from the page.

## anno.addHandler(type, handler)

Adds an event handler function. Code example:

    // Logs newly-created annotations to the console
    anno.addHandler('onAnnotationCreated', function(annotation) {
      console.log(annotation.text);
    });

Annotorious issues the following events:

* _onMouseOverMedia(event)_ - fired when the mouse enters an annotatable image
* _onMouseOutOfMedia(event)_ - fired when the mouse enters an annotatable image
* _onMouseOverAnnotation(event)_ - fired when the mouse enters an annotation
* _onMouseOutOfAnnotation(event)_ - fired when the mouse leaves an annotation
* _onSelectionStarted(event)_ - fired when the user has started a selection on an image
* _onSelectionCanceled(event)_ - fired when the user has canceled a selection on an image
* _onSelectionCompleted(event)_ - fired when the user has completed a selection
* _onSelectionChanged(event)_ - fired when the user has changed a selection
* _beforePopupHide(popup)_ - fired just before the annotation info popup window hides
* _onAnnotationRemoved(annotation)_ - fired when an annotation is removed from an imgae
* _onAnnotationCreated(annotation)_ - fired when an annotation was created