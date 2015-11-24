[Back to Outline](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-1.-Outline) | [Previous Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-10.-Export) | [Next Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-12.-Libraries)  

# Basic Operation

In general, the layers panel should mirror the standard layers panel in Photoshop, though some interactions differ slightly and not all interactions from the standard Photoshop layers panel are available in the Design Space panel. 

* Double-click the layers panel header to expand or collapse the panel. The tooltip shows instructions appropriate for the panel's current state.
* Click a layer to select it. The selected layer is highlighted.
* Selected layers (and only selected layers) show icons on the right to toggle visibility and on-canvas locking. Clicking those icons toggles their state.
* All descendants of selected groups are subtly highlighted. Selected descendents of selected groups are also subtly distinguished.
* Command-click an unselected layer to add it to the current selection, or a selected layer to remove it from the current selection.
* Shift-click to select a range of layers. (The specifics should match standard PS behavior.)
* Double-click a layer-name to edit the layer name. Escape to dismiss the change, enter to commit the change. (Tab-to-rename-multiple is not currently implemented.)
* Layer icons and their tooltips indicate the type of the layer.
* Type icons have warning badges and styling if either the layer has missing fonts or requires reflow. Broken smart objects have warning badges and styling as well.
* Double-click a type, vector and smart-object layer ICON to edit that layer.

# Groups
* Click a group layer's icon to collapse or expand the group.
* Option-click a group layer's icon to expand or collapse all descendants.

# Reordering
* Drag one or more selected layers and drop them above or below another layer (or "on" a group layer) to reorder the selected layers.
* When dropping a set of selected layers, their relative order should be preserved.
* When dropping on a group, the dropped layers should appear at the top of the index.
* Dropping on a closed group should work identically to dropping on an expanded group layer.
* Drop layers anywhere in the layers panel beneath the bottom layer to position the selected layers at the bottom of the index. (This has been a source of bugs in the past, especially in the presence of background layers.)
* There is a maximum group depth of 9.
* Artboards can't be dropped inside of groups.

[Back to Outline](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-1.-Outline) | [Previous Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-10.-Export) | [Next Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-12.-Libraries)  