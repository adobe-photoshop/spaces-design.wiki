The following DevTools snippets can make working with Spaces/Design Space easier. 

Instructions for installing and using snippets are [here](https://developer.chrome.com/devtools/docs/authoring-development-workflow#snippets).

## `all-events.js`
This snippet will print out the command name and action descriptors of events being played in native Photoshop.

This option is available from menu **`Debug > Log Descriptor Events`**

```javascript
(function () {
    var descriptor = require("adapter").ps.descriptor,
        logModule = require("js/util/log");
 
    window.__PG_DEBUG__ = true;
    logModule.enableAll();
        
    descriptor.on("all", function (eventID, obj) {
        var str = "('" + eventID + "', " + JSON.stringify(obj, null, " ") + ");";
        logModule.debug(str);
    });
    
    window.log = logModule.debug.bind(logModule);
}());
```

## `echo-play.js`
This snippet will write out all get and play commands being sent to Photoshop, and their responses

This option is available from menu **`Debug > Log Descriptor Events`**

```javascript
(function () {
    var Descriptor = require("adapter").ps.descriptor,
        log = require("js/util/log");

    log.enableAll();

    var originalPlay = Descriptor.play;
    var originalBatchPlay = Descriptor.batchPlay;
    var originalGet = Descriptor.get;

    Descriptor.play = function (name, descriptor, options) {
        var str = "('" + name + "', " + JSON.stringify(descriptor, null, " ") + ", " +
            JSON.stringify(options, null, " ") + ");";
        log.debug("play: " + str);
        return originalPlay.call(Descriptor, name, descriptor, options).then(function (result) {
            log.debug("play result: " + JSON.stringify(result, null, "  "));
            return result;
        });
    };

    Descriptor.batchPlay = function (commands, options, batchOptions) {
        var str = "(" + JSON.stringify(commands, null, " ") + ", " +
            JSON.stringify(options, null, " ") + ", " +
            JSON.stringify(batchOptions, null, " ") + ");";
        log.debug("batchPlay: " + str);
        return originalBatchPlay.call(Descriptor, commands, options, batchOptions).then(function (result) {
            log.debug("batchPlay result: " + JSON.stringify(result, null, "  "));
            return result;
        });
    };

    Descriptor.get = function (reference) {
        log.debug("get: " + JSON.stringify(reference, null, ""));
        return originalGet.call(Descriptor, reference).then(function (result) {
            log.debug("get result: " + JSON.stringify(result, null, "  "));
            return result;
        });
    };

}());
```

## `ps-events.js`
Yet another snippet to echo notifications in Design Space (from [this page](http://sol.corp.adobe.com/Photoshop/SpacesJavaScriptSnippets)).
```
var psNotifierHandler = function(err, type, info) {console.log("ps-notification:'" + type + "'  info:" + JSON.stringify(info));};
_spaces.setNotifier(_spaces.notifierGroup.PHOTOSHOP, {}, psNotifierHandler);
```

## `classic-ui-and-menu.js`
The following snippet will turn on classic Photoshop overlay, without switching to classic Photoshop (**will break UI and certain functionality!**)

```javascript
window._spacesToggled = (window._spacesToggled === undefined) ? true : window._spacesToggled;

(function () {
    var ui = require("adapter").ps.ui;
    var flux = require("js/main").getController().flux;

    if (window._spacesToggled) {
        ui.setClassicChromeVisibility(true);    
        ui.installMenu({}, {});
    } else {
        ui.setClassicChromeVisibility(false);
        flux.actions.menu.beforeStartup();
    }

    window._spacesToggled = !window._spacesToggled;
}());
```

## `current-layer.js`
This snippet will print out the currently selected layer's descriptor

This option is available from menu **`Debug > Load Debugging Helpers`**

```javascript
var d = require("adapter/ps/descriptor");

d.get("layer").then(function (result) { return JSON.stringify(result, null, " "); }).then(console.log.bind(console));
```

## `load-flux.js`
This snippet will load Flux to a variable for use in console

This option is available from menu **`Debug > Load Debugging Helpers`**

```javascript
flux = require("js/main").getController().flux;
```

## `echo-transform.js`
This snippet will print out request/response of all transform commands
```javascript
/**
 * This snippet will print any of the transform commands we're sending Photoshop
 * and their results
 **/
(function () {
    var Descriptor = require("adapter/ps/descriptor");
        log = require("js/util/log");

    log.enableAll();

    var originalBatchPlay = Descriptor.batchPlay;

    Descriptor.batchPlay = function (commands, options, batchOptions) {
        commands.forEach(function (command) {
           if (command.name === "transform") {
               log.debug("Transform command being sent:");
                log.debug(JSON.stringify(command, null, " "));
           }
        });
        return originalBatchPlay.call(Descriptor, commands, options, batchOptions).then(function (result) {
            result.forEach(function (res) {
                if (res.hasOwnProperty("freeTransformCenterState")) {
                    log.debug("Transform result from Photoshop:");
                    log.debug(JSON.stringify(res, null, " "));
                };
            });
            return result;
        }).catch(function (err) {
            log.debug(err);
            log.debug(JSON.stringify(commands, null, " "));
        });
    };

}());
```

## Headlights Patch

This option is available from menu **`Debug > Log Headlights Events`**

```javascript
// This snippet will monkey patch headlights.logEvent calls so 
// we can see what's being sent to Headlights
(function () {
    var headlights = require("js/util/headlights"),
        Promise = require("bluebird");

    // Set to true if you still want logging
    var LOG_TO_HEADLIGHTS = false;

    var originalLog = headlights.logEvent;

    headlights.logEvent = function (category, subcategory, event) {
        console.log("Logging:",category, subcategory, event);
        if (LOG_TO_HEADLIGHTS) {
           return originalLog.call(headlights, category, subcategory, event); 
        } else {
            return Promise.resolve();
        }
    };
}());
```