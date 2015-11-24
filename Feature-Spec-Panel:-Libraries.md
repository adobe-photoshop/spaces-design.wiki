[Back to Outline](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-1.-Outline) | [Previous Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-6.-Sampler) | [Next Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-8.-Appearance)  

### Canvas Interactions


### Modifiers 
- If the user selects "Create New Library" from the dropdown, the option to type a new library name appears. If there is no text inputted, pressing "Enter" will not prompt any behavior. Else, pressing "Enter" commits the text as the title of the new library. 

- If the user selects "Rename Library" from the dropdown, the option to type a new name for the library. Pressing "Enter" commits the text -- changed or unchanged.  

- If the user double clicks on the name of a library to edit it, pressing "Enter" commits the changes. 

### Panel Interactions
- Double clicking on the "Libraries" panel header will collapse and expand the Libraries panel.

- Clicking the dropdown at the top of the panel will allow the user to switch libraries, create a new library, rename a library, or delete a library. 

- If the user creates a new library, the option to add a new name for the library appears. If the user creates the library, the new library name should appear in the dropdown thereafter. 

- If the user deletes a library, a dialog should appear asking the user to confirm their decision to delete the library. If the user chooses to delete the library, the name of the library should be removed from the dropdown list and the library panel should revert back to showing the contents of the first library in the dropdown list, My Library. 

- Clicking the "Share" icon should open a webpage to prompt the user to enter their Adobe credentials to access their Creative Cloud account for assets. Once the user is logged in, the library he/she is prompted to input the information for the person they chose to share this library with. 

- Clicking the "Send Link" icon should open a webpage to prompt the user to enter their Adobe credentials to access their Creative Cloud account for assets. Once the user is logged in, he/she is prompted with the decision to make a public link to their library on the cloud. 

- Clicking the "View on Website" icon should open a webpage to prompt the user to enter their Adobe credentials to access their Creative Cloud account for assets. Once the user is logged in, the user can view his/her libraries and assets on the web. 

### All Libraries
- If the name of the library is clicked on, the row should become highlighted and three icons should show up to the right of the name (Send link, View on website, and Delete). If the name is clicked again, the row should de-select and the icons should go away. 

- Double clicking on the title of the library should make its name editable. 

### Color Libraries
- If a shape layer is selected and the color swatch of a color library is clicked on, the shape should take the color of the swatch.

- If a shape layer is selected and has a fill or stroke, there should be icons at the bottom of the libraries panel that indicate this -- "Add Text Color" and "Add Stroke Color". The left color swatch corresponds to the fill and the right color swatch corresponds to the stroke. If these icons are active, clicking on either should create a new "Color Library" with the corresponding color in the preview and the hex value of the color. 

### Character Styles
- If a text layer is selected, pressing the "Add Character Style" will create a new Character Style library with the properties of font, color, size, and leading. 

- If a text layer is selected and the user clicks the preview of a Character Style, the font, color, size, and leading will all be applied to this layer. 


### Layer Styles
- If a layer is selected that has effects applied to it, the "Add Layer Style" icon will be active at the bottom of the panel. Clicking that will create a new Layer Style library. 

- If a layer is selected that can supported effects (i.e. text layer, shape layer), clicking the preview of a Layer Style library will apply the effects to that layer. 


### Graphics
- If the preview of a Graphics library is doubled clicked, the file will open in a new tab and the user is able to make edits to that graphic. 

- The user is able to preview of a Graphics library, drag it to the canvas, and have the graphic be placed on the canvas on a new layer. This layer will take the name of the Graphics library and is a cloud linked smart object, therefore will have the corresponding icon next to its name in the layers panel. 

- If a shape or pixel layer is selected, the bottom icon "Add Graphic" in the Libraries panel should be active. If clicked, a Graphics library should be created and able to use. 

[Back to Outline](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-1.-Outline) | [Previous Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-6.-Sampler) | [Next Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-8.-Appearance)  