### Preamble
The user interface elements in Designshop are contextual, either displaying information on the selected layer(s) or the current document. Given a selection of mixed layers, the properties that are applicable to _any_ of the selections should be displayed. In other words, the display of UI widgets is additive, so that it is possible to operate on any of the layers that support a particular modification, instead of requiring that the user fine-tune the selection. See the [[Mixed Layers|Mixed Layers]] section below for an example. 

The sections below are listed in priority order.

### 1. Text Layers
_Transform_
* Width / Height
* X / Y Position
* Rotate / Flip / Swap

_Style_
* Opacity / Blending
* Type Section
* Drop Shadows
* Inner Shadows

### 2. Vector Layers
_Transform_
* Width / Height
* X / Y Position
* Rotate / Flip / Swap

_Style_
* Opacity / Blending
* Vector Section
* Fill 
* Stroke
* Drop Shadows
* Inner Shadows

### 3. [Mixed Layers] _(Given a Selection of Vector + Text Layers)_
_Transform_
* Width / Height
* X / Y Position
* Rotate / Flip / Swap

_Style_
* Opacity / Blending
* Vector Section
* Type Section
* Fill
* Stroke
* Drop Shadows
* Inner Shadows

### 4. Groups
_Transform_
* Width / Height
* X / Y Position
* Rotate / Flip / Swap

_Style_
* Opacity / Blending
* Fill
* Stroke
* Drop Shadows
* Inner Shadows

### 5. Artboards
_Transform_
* Artboard Width / Height
* Artboard X / Y

_Artboard Presets_
* iOS
* Android
* Desktop

### 6. Document  _(No Layers Selected)_
_Transform_
* Document Width / Height
* Color space

_Libraries? Baseline Grid?_

Section name and functionality TBD…
_Check out this for inspiration: http://cedvel.com/_



### 7. Smart Objects
_Transform_
* Width / Height
* X / Y Position
* Rotate / Flip / Swap

_Style_
* Opacity / Blending
* Fill
* Stroke
* Drop Shadows
* Inner Shadows

### 8. Pixel Layers
_Transform_
* Width / Height
* X / Y Position
* Rotate / Flip / Swap

_Style_
* Opacity / Blending
* Fill
* Stroke
* Drop Shadows
* Inner Shadows
