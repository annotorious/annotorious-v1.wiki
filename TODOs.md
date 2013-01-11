# TODOs (almost in order of priority...)

This page lists the major upcoming TODOs for Annotorious. There may be some overlap with the [issues listed in our issue tracker](https://github.com/annotorious/annotorious/issues?state=open). But in general, this page is more about general 'housekeeping' issues to be addressed at some point, as well as longer-term roadmap issues (whereas the issues in the tracker are usually immediate bugs or upcoming enhancements). 

* Cleanup coordinate handling - be consistent with the use of x/y, {x:x, y:y}, and geom.Point (i.e.: pick one!)
* OpenLayers module (80% finished!)
* Polygon selection plugin (50% finished!)
* Point selection plugin
* Attach storage according to [OKFN Annotator Store](http://github.com/okfn/annotator/wiki/Storage protocol)
* Should we add the stylesheet via JS? Would make Annotorious integration a 1-liner!
* Editing of existing annotations
* Make selection move/resizable after it is created
* Implement freehand draw selection
* Seadragon AJAX support
* Leaflet.js support
* Make soft fade effects work on Internet Explorer
* Add support for the [toponym selection tool](http://github.com/rsimon/toponymotator)
* ~~Make Annotorious work on pages with dynamically loaded images (e.g. image carousels)~~ __DONE__
* ~~Annotorious event system needs a little pruning/cleanup~~ __DONE__
* ~~Cleanup CSS class naming~~ __DONE__
* ~~Expose the most relevant JS methods to the outside world~~ __DONE__
* ~~Clean up popup event lifecycle~~ __DONE__
* ~~Make MOUSE_OVER/OUT_OF_ANNOTATABLE_MEDIA events fire properly~~ __DONE__
* ~~Refactor 'Popup' into separate class~~ __DONE__
* ~~Clean up the OKFN Annotator plugin implementation (needs to work in ADVANCED COMPILATION mode~~ __DONE__
* ~~Support lazy loading of image annotation overlays~~ __DONE__
* ~~Make Yuma2 work on pages with multiple images~~ __DONE__
* ~~Make Yuma2 work on pages with floating/flexible layouts~~ __DONE__
* ~~Deleting existing annotations~~ __DONE__
* ~~Create an OKFN Annotator Plugin wrapper~~ __DONE__
* ~~Change the way activation works: activation no longer via JavaScript but via a CSS class~~ __DONE__
* ~~Popup annotation text bubble~~ __DONE__
* ~~Popup annotation create/edit form~~ __DONE__
* ~~Clean up namespacing (it's a bit messy after the last refactoring)~~ __DONE__
* ~~Central event bus/event broker to keep code tidy~~ __DONE__
* ~~Custom mouseover/mouseout events for annotation shapes~~ __DONE__