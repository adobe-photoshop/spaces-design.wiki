## Startup

* **Font initialization:** This is not actually slow any longer. It seems to take ~200ms.
* **Application initialization:** I'm not sure how much this would help, but we always need to know a) the list of currently open document IDs; b) the list of recent files as soon as possible on startup; c) the current window transform; and d) the current tool. Conceivably the plugin could invoke the HTML page with this information right in the query string (i.e., it could load "index.html?docs=1,2,3&recentFiles=foo/bar.psd,foo/baz.psd"... ). The HTML app always makes the same blocking calls to disable various OWL features, enable overscroll, disable target paths, etc. Conceivably there could be some more efficient way to do this.

## Document initialization

## Document selection/activation

## Layer targeting

## Canvas interaction

Doesn't seem terrible to me, but I can repro a difference with the "Flat Style" PSD by dragging around the iPhone screen layer. Notes from Jesper:

    In our meeting with Romania today we were asked about why dragging layers is slower with the HTML UI showing than without.

    I instrumented PS and found the following:
    - PerformModalTask is *not* being called during the drag interaction
    - SendImmediateNotification is *not* being called during the drag interaction
    - We are not receiving any "phone home" messages during the drag interaction
    - The Cef timer is active and continues to call CefDoMessageLoopWork (which in turn does stuff with the OS event queue)

    So a test could be to decrease the Cef timer frequency and see if that affects drag performance.
    As a start we could simply allow Settings.json to override the cef timer frequency.


## Zoom in/out

I don't think the issue is in JavaScript per se, but the action descriptor we're executing seems to be calling into a different procedure than whatever zoom in/out is doing in standard PS. Note that in standard PS the canvas animates while zooming, and the operation seems to start more quickly.