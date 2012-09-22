The project consists of JavaScript source code, HTML templates and CSS. The project layout is as follows (square brackets are provided Google Closure namespaces):

    css/
       main.css

    src/
       modules/
          image/
             - image_annotator.js    -- [ yuma.modules.image.ImageAnnotator ]
             - image_viewer.js       -- [ yuma.modules.image.ImageViewer ]

       geometry/
          - point.js                 -- [ yuma.geom.Point ]
          - polygon.js               -- [ yuma.geom.Polygon ] 
          - rectangle.js             -- [ yuma.geom.Rectangle ]

       selection/
          - drag_selector.js         -- [ yuma.selection.DragSelector ]

       - annotation.js               -- [ yuma.annotation ]
       - editor.js                   -- [ yuma.editor ]
       - events.js                   -- [ yuma.events ]
       - storage.js                  -- [ yuma.storage ]

    templates/
       annotator_templates.soy
       image_templates.soy
   