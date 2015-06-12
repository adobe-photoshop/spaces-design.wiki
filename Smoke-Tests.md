### ---Basic---
- [x] App launches without errors
- [x] Open various PS supported files (.psd, .jpg, .gif, .png, .tif, .pdf)
- [x] Create new doc
- [ ] Switch between 2 or more open docs
- [ ] Copy/paste/duplicate/drag between 2 open docs
- [x] Tools: Add shape layers (Rectangle, Ellipse)
- [x] Tools: Modify shapes with Pen tool
- [x] Tools: Superselect: Move layers on canvas, nav in/out of groups (2x click, Esc)
- [x] Panels: Transform: change dimensions, position, and orientation (flip) of layers
- [x] Panels: Layer (Pages): re-order, rename, group
- [x] Save 
- [x] Close
- [x] Quit  

---
## ---Tools---

### Super Select Tool  
- [x] Single click and drag will select a single layer/group
- [x] Double click will drill into a group
- [x] Esc key will back out of a group(s) (to no selected layers unless Alt/Opt modifier is used)
- [x] Cmd/Crtl + Single click will select a single layer
- [x] Tab key will cycle through layers/groups in layers panel  

---
## ---Panels---

### Transform

#### Align
*(not implemented)*

#### Dimensions (W, H)
- [x] W, H reflect dimensions of selected layer
- [x] No layers selected reflects document dimensions
- [x] Accept math computations (e.g. 8*5, 100/2, 500-20, 400+300)
- [x] Handles negative numbers, text and garbage entries gracefully
- [x] Shows `Mixed` for multiple selections
- [ ] Maintains proportions when Link is enabled (not implemented)
- [x] Updates multiple selections or group when value is changed

#### Position (X, Y)
- [x] X, Y reflect position of selected layer relative to document dimension (0,0 is flush upper left)
- [x] With no layers selected, position fields should not be shown 
- [x] Accept math computations (e.g. 8*5, 100/2, 500-20, 400+300)
- [x] Handles negative numbers, text and garbage entries gracefully
- [x] Shows `Mixed` for multiple selections
- [ ] When Delta is enabled, layer will move by entered values (+ or -) based on current position from top left as target (not implemented)
- [x] Updates multiple selections or group when value is changed

#### Rotation
*(not implemented)*

#### Flip
- [x] Disabled when no doc is open
- [x] Disabled when doc is open and no layer is selected 
- [x] Flip H and V on layer selections: single, multiple selected (range and random), groups
- [x] Flip H and V on layer types: text, shape, smart
- [ ] Flip H and V on layers with multiple styles: drop shadow, inner shadow, stroke, fill, gradient (not implemented yet)

#### Radius
*(not implemented)*