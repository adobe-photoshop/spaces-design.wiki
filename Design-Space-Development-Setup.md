# Overview

Photoshop Design Space is an HTML5 application that runs in a custom browser environment provided by a native Photoshop plugin. This plugin, called the Spaces plugin, is based on the Chromium Embedded Framework (an embeddable version of Chromium, the open-source basis of Google's Chrome web browser), and provides direct access to the Photoshop scripting API via additional native JavaScript functions. This document describes how to configure Photoshop and the Spaces plugin to load either the Design Spaces HTML5 sources hosted at this repository or (for the highly adventurous) your own HTML5 sources.

# Configuring Photoshop and the Spaces plugin

The Spaces plugin first shipped in Photoshop CC 2015 version 16.0 in June 2015 as a technology preview. Technology previews are not considered and stable and ready for use by most customers, and hence are not enabled by default. To use the Spaces plugin and Design Space, it must first by enabled in the Photoshop preferences:

![Enable Design Space Technology Preview](https://s3.amazonaws.com/f.cl.ly/items/3H2j061p2m0n0d232Z46/Image%202015-06-13%20at%2012.23.37%20PM.png "Enable Design Space Technology Preview")

As noted in the Design Space technology preview description above, the Spaces plugin requires either Mac OS 10.10 Yosemite or Windows 8.1 (64bit) to run.

After enabling the Design Space technology preview, the Spaces plugin will be loaded and the Design Space HTML5 application will be immediately loaded. The HTML5 sources loaded are those that are shipped with the Spaces plugin, which resides at `.../Required/Plug-ins/Spaces`, along with other default Photoshop plug-ins. On Mac, this directory structure is within the app bundle, and on Windows it is next to the executable. 

With Design Space loaded, you can return to standard Photoshop using the menu command `Window > Return to Standard Photoshop`, and in standard Photoshop you can load Design Space with the menu command `Window > Design Space (Preview)`. When Photoshop starts up, it will load whichever environment was running during the previous shutdown.  

Along with the native Photoshop plug-in, the Spaces plug-in directory also contains:

1. A `www/` directory, which contains a `manifest.json` file and a `src/` subdirectory. A compiled version of the Design Space HTML5 sources are found within the `src/` subdirectory, and the `manifest.json` file describes the basic structure of that subdirectory so that the Spaces plugin can load the application.
2. A `settings.json` file, which controls some basic parameters of the Spaces plugin.
3. A `SpacesExtension.js`, which documents the native JavaScript functions available at runtime to access the Photoshop scripting API and other plug-in functionality.

([See here](https://github.com/adobe-photoshop/spaces-design/wiki/Overriding-The-Installed-Default-Design-Space-Content) for more information about the location of this directory.)
# Working with the Design Space sources