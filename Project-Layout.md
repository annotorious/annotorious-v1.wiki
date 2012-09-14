The project consists of JavaScript source code, HTML templates and CSS. The project layout is as follows (square brackets are provided Google Closure namespaces):

    css/
       main.css

    src/
       annotators/
          image/
             - image_annotator.js    -- [ yuma.annotators.image.ImageAnnotator ]
             - image_viewer.js       -- [ yuma.annotators.image.ImageViewer ]

       model/
          geometry/
             - point.js              -- [ yuma.model.geom.Point ]
             - polygon.js            -- [ yuma.model.geom.Polygon ] 
             - rectangle.js          -- [ yuma.model.geom.Rectangle ]
          - annotation.js            -- [ yuma.model.Annotation ]

       selection/
          - drag_selector.js         -- [ yuma.selection.DragSelector ]

       - events.js                   -- [ yuma.events ]
       - storage.js                  -- [ yuma.storage ]

    templates/
       annotator_templates.soy
       image_templates.soy
   