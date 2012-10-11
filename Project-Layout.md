The project consists of JavaScript source code, HTML templates and CSS. The project layout is as follows (square brackets are provided Google Closure namespaces):

    css/
       main.css
       
    externs/
       okfn_annotator.js  

    src/
       geometry/
          - geom.js                  -- [ yuma.geom ]
          - point.js                 -- [ yuma.geom.Point ]
          - polygon.js               -- [ yuma.geom.Polygon ] 
          - rectangle.js             -- [ yuma.geom.Rectangle ]

       modules/
          image/
             - im_annotator.js       -- [ yuma.modules.image.ImageAnnotator ]
             - im_viewer.js          -- [ yuma.modules.image.Viewer ]
             - image_module.js       -- [ yuma.modules.image.ImageModule ]
             - okfn_im_plugin.js     -- [ yuma.okfn.ImagePlugin ]
          - modules.js               -- [ yuma.modules ]

       selection/
          - drag_selector.js         -- [ yuma.selection.DragSelector ]

       - annotation.js               -- [ yuma.annotation ]
       - editor.js                   -- [ yuma.editor ]
       - events.js                   -- [ yuma.events ]
       - popup.js                    -- [ yuma.viewer ]
       - storage.js                  -- [ yuma.storage ]

    templates/
       annotator_templates.soy
       image_templates.soy
   