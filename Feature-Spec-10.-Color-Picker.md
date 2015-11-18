[Back to Outline](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-1.-Outline) | [Previous Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-6.-Sampler) | [Next Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-8.-Appearance)  

### Canvas Interactions
- If the color picker is open and the layer selection is changed via the canvas or layers panel, the color picker should remain open. Any change in layer selection should be reflected in the color picker inputs -- color swatch, rgba value, gradient color circle position, RGB value, HSB value, opacity value, and vertical color picker circle position. 

- If the color picker is closed and the layer selection changes, the color picker should remain closed and only the swatch should update color to the color of the currently selected layer.

- If there is no layer selected at all, the color picker should close and disappear. 

- If the user changes the position of the circle on the gradient color picker or the vertical color picker, the corresponding property on the currently selected layer should update. e.g. If a rectangle layer is selected, if fill color picker is opened, and if the user changes the circle position on the gradient color picker from green to red, the fill of the rectangle should update from green to red. 

- If a shape layer has its fill or stroke toggled off, and a new color is picked via the color picker, the fill or stroke should update to the newly chosen color and the corresponding property should be toggled on to show the updated color selection. 


### Modifiers 
- If the color picker is open and "Esc" is hit, the color picker should close. 
- When any input field in the color picker is chnaged, "Enter" commits the value and updates the color value in all fields of the color picker in order to reflect the new rgba value.

### Panel Interactions
- When a color swatch is clicked, the color picker dialog should open. 


[Back to Outline](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-1.-Outline) | [Previous Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-6.-Sampler) | [Next Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-8.-Appearance)  