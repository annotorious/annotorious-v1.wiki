# Plugins

Annotorious provides a simple plugin mechanism for extensions. You can add a plugin to Annotorious using the JavaScript syntax below. The ``opt_config_options`` parameter is an optional object literal providing configuration options for the plugin. 

    anno.addPlugin('myPlugin', opt_config_options);
    
__Please note that at the moment, plugins are only supported in the standalone version of Annotorious, not in the OKFN Annotator version!__

## Available Plugins

* __Parse Plugin.__  A cloud storage plugin to store annotations on the [Parse.com platform]
  (http://parse.com) hosting service. Kindly contributed by [@dommmel](http://twitter.com/dommmel), and
  available [here](http://github.com/dommmel/annotorious-parse-plugin).

* __ElasticSearch Plugin.__ The _ElasticSearch Plugin_ can be used to persist annotations in a vanilla
  [ElasticSearch](http://www.elasticsearch.org/) installation. It is currently in an alpha state and 
  available [here](http://github.com/annotorious/annotorious-elasticsearch-plugin).

## Creating Your Own Plugins

Information on how to write your own Annotorious Plugins [is available here](https://github.com/annotorious/annotorious/wiki/Developing-Plugins).