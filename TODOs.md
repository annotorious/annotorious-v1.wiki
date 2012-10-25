# TODOs (almost in order of priority...)

* Cleanup CSS class naming
* Clean up popup event lifecycle - there should be a 'beforePopupHidden' and a 'popupHidden' event. Right now things are a little messy
* Attach storage according to [OKFN Annotator Store](http://github.com/okfn/annotator/wiki/Storage protocol)
* Expose the most relevant JS methods to the outside world: addAnnotation, removeAnnotation, addHandler, new ImageAnnotator(image)
* Should we add the stylesheet via JS? Would make Yuma integration a 1-liner!
* Make Yuma2 work on pages with dynamically loaded images (e.g. image carousels)
* Editing existing annotations
* Make selection move/resizable after it is created
* OpenLayers and/or Seadragon AJAX support
* Make soft fade effects work on Internet Explorer
* Implement Point and Polygon shape selection
* Implement freehand draw selection
* Add support for the [toponym selection tool](http://github.com/rsimon/toponymotator)
* ~~Make MOUSE_OVER/OUT_OF_ANNOTATABLE_MEDIA events fire properly~~ __DONE__
* ~~Refactor 'Popup' into separate class~~ __DONE__
* ~~Clean up the OKFN Annotator plugin implementation (needs to work in ADVANCED COMPILATION mode~~ __DONE__
* ~~Support lazy loading of image annotation overlays~~ __DONE__
* ~~Make Yuma2 work on pages with multiple images~~ __DONE__
* ~~Make Yuma2 work on pages with floating/flexible layouts~~ __DONE__
* ~~Deleting existing annotations~~ __DONE__
* ~~Create an OKFN Annotator Plugin wrapper~~ __DONE__ (but very alpha)
* ~~Change the way activation works: activation no longer via JavaScript but via a CSS class~~ __DONE__
* ~~Popup annotation text bubble~~ __DONE__ (but needs some style)
* ~~Popup annotation create/edit form~~ __DONE__ (but needs some style)
* ~~Clean up namespacing (it's a bit messy after the last refactoring)~~ __DONE__
* ~~Central event bus/event broker to keep code tidy~~ __DONE__ (but needs fix to work with multiple annotatable images!)
* ~~Custom mouseover/mouseout events for annotation shapes~~ __DONE__
