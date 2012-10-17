# Developers

We're using Google's [Closure Tools](http://developers.google.com/closure/). I recommend using the [plovr](http://plovr.com/) build tool to get started quickly. (Plovr requires Java to be installed on your system.)

* Run ``java -jar plovr/plovr.jar serve standalone.json`` and open ``index_standalone.html`` to run the Yuma2 standalone version
* Run ``java -jar plovr/plovr.jar serve okfn_plugin.json`` and open ``index_okfn.html`` to run Yuma2 as an OKFN Annotator plugin
* To build the minified JavaScript, run ``java -jar plovr/plovr.jar build standalone.json > yuma2.min.js`` (or ``java -jar plovr/plovr.jar build okfn_plugin.json > yuma2.min.js``), replacing 'yuma2.min.js' with a file name of your choice
* Note: the version of plovr I included in this repository is the February 2012 release ([plovr-4b3caf2b7d84.jar](http://code.google.com/p/plovr/downloads/detail?name=plovr-4b3caf2b7d84.jar&can=2)).

# Architecture

## Yuma Modules

### The Image Module

TODO move into a separate page

* Image Annotator

* Image Viewer

* OKFN Image Annotation Plugin

## The Event Broker

## Yuma GUI Widgets

### The Editor

### The Popup

## Selectors

## JavaScript API

## Yuma Plugins