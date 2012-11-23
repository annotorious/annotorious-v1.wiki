# Plugins

Annotorious provides a simple plugin mechanism for extensions. You can add a plugin to Annotorious using the JavaScript syntax below. The ``opt_config_options`` parameter is an optional associative array providing configuration options for the plugin. 

    anno.addPlugin('myPlugin', opt_config_options);
    
__Please note that plugins are only supported in the standalone version of Annotorious, not in the OKFN Annotator version.__

## ElasticSearch Plugin

The _ElasticSearch Plugin_ is a demo plugin that is part of the standard Annotorious distribution. It can be used to persist annotations in a vanilla [ElasticSearch](http://www.elasticsearch.org/) installation Add the plugin in the following way:

    anno.addPlugin('ElasticSearchStorage', {
      /** The storage server base URL **/
      base_url: 'http://www.example.com/storage'
    });

## Creating Your Own Plugins

Information on how to write your own Annotorious Plugins [is available here](https://github.com/annotorious/annotorious/wiki/Developing-Plugins).