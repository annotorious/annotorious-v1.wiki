# Developers

Annotorious makes heavy use of the [Google Closure Library](http://developers.google.com/closure/) underneath the hood. This might take a little bit of getting used to if you haven't worked with this library before. But other than that, Annotorious is just plain old JavaScript.

To get started quickly, I recommend using the [plovr](http://plovr.com/) build tool. plovr includes all necessary Closure library dependencies, and is packaged into the Annotorious source code project in the ``plovr`` folder. So __there's no need for a separate download or installation__. The only pre-requisite is that you need to have Java installed on your system.

_Note: the version of plovr I included in this repository is the October 2012 release ([plovr-eba786b34df9.jar](https://code.google.com/p/plovr/downloads/detail?name=plovr-eba786b34df9.jar&can=2&q=))._

## Hacking on Annotorious 

In the project directory, run

    java -jar plovr/plovr.jar serve standalone.json

This will serve the compiled Annotorious JavaScript code (standalone version) on an embedded server. Simply open ``test/image/index_standalone.html`` for a test page that uses it. Any change you make to the code will be effective immediately, as soon as you refresh the test page in your browser. If you want to hack on the OKFN Annotator plugin version of Annotorious, run

    java -jar plovr/plovr.jar serve okfn_plugin.json 

and open the OKFN Plugin test page ``test/image/index_okfn.html`` in your browser.

## Building Minified JavaScript

To build the minified JavaScript for Annotorious (standalone version), run

    java -jar plovr/plovr.jar build standalone.json > annotorious.min.js

To build the minified JavaScript for the Annotorious OKFN Annotator plugin, run

    java -jar plovr/plovr.jar build okfn_plugin.json > annotorious.okfn.js

## Developing Annotorious Plugins

Information on how you can develop plugins to Annotorious are here:

* [Developing Plugins](Developing-Plugins)

## Understanding the Code

Information to help you find your way around the source code is available on these Wiki pages:

* [Project Layout](Project-Layout)
* [A Guided Tour of the Annotorious Source Code](A-Guided-Tour-of-the-Annotorious-Source-Code)
* [Future Work/TODOs](TODOs)
