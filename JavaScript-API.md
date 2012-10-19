# JavaScript API (Work in Progress!)

Annotorious provides a JavaScript API you can use to add/remove/change annotations, hook into Annotorious' event lifecycle, etc. All functionality is exposed via a global ``anno`` object.

## Getting, Adding and Removing Annotations

    anno.getAnnotations(opt_image_src);

Returns the annotations currently on the page. The return type is an array of annotations. Use the optional ``opt_image_src`` parameter to get only the annotations for the image with the specified URL.

    anno.addAnnotation({
      /** The URL of the image where the annotation should go **/
      src : 'http://www.example.com/myimage.jpg',
     
      /** The annotation text **/
      text : 'My annotation',
     
      /** The annotation shape **/
      shape : {
        /** The shape type: 'Rectangle', 'Point' or 'Polygon' **/
        type : 'Rectangle',
       
        /** The shape geometry **/
        geometry : { x : 10, y: 10, width : 40, height: 60 }
     }
   });
   
Creates a new annotation and adds it to the page.

    anno.removeAnnotation(annotation);
    
Removes an annotation from the page.

## Annotorious Lifecycle Events

TODO