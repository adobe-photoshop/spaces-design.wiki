### Designshop v.1 Guiding Themes
* For Screen Designers
* Vector-first 
* In-context editing, focus on canvas
* Show what you need, when you need it
* Modal-less: Fluidity, Less Clicks

| **V.1 Platform Support** |
| ---------------- |
|  * English Only |
| * Win 8.1 64-bit |
|  * Mac OS 10.10 |

| **Core Workflows (Shapes, Text, Layout)** | **Minimal Workflow:**
| -------- | -------- | 
| - Create a device friendly interactive web page   | 1. Open or create a new file (handle unsupported layer/file types: 3D, etc.) |
| - Icon design for mobile apps   | 2. Create, name, and group layers: vector, text, pixel |
| - Create designs for mobile app	  | 3. Apply styles: stroke, fill, drop, inner, gradient | 
|  | 4. Manipulate layers: select, move, transform |
|  | 5. Navigate and alter Layer hierarchy |
|  | 6. Save |
|  | 7. Export	|
		
***
### [[Smoke Tests|Smoke Tests]]

---
	
### App areas for Implementation and Test
1.	**Menus**   
  1.1.	Populated and functioning, File -> Open, Close, etc.   
   
2.	**Tools**   
  2.1.	Move (Super Select)   
  * Navigation: moving objects on canvas (smart guides?: distance, align overlay)   
  * Selecting: drilling into/out of group hierarchy   
  * Hover/mouseover highlighting 

  2.2.	Shapes   
  * Rectangle*   
  * Ellipse*   
  * Other (polygon/triangle) 
   
  2.3.	Pen/Path   
  2.4.	Text   
  2.5.	Layout   
  * Grid   
  * Guides   
  * Smart Guides   
  * Guides from Layers/Objects/Shapes?   
  * Artboards?  
 
  2.6.	Super Sample (Eye Dropper Picks up entire style?)   
  2.7.	Switch to Photoshop (toggle, Cmd/Ctrl+`)   

3.	**Canvas (infinite)**   
  3.1.	Context menus (focus dependent: defaults-independent/always present, layer, tool)   
  3.2 Panning (i.e. overscroll)

4.	**Document**   
  4.1. Multiple document switching  
  4.2 2-up View  
  4.3 Drag/drop move/copy  
  4.4 Styles roundtrip (and handle cases where they were changed in PS native)  

5.	**Panels**   
  5.1.	*Transform*   
  * Align: vertical/horz center, left, right, top, bottom   
  * Distribute: vertical/horz center, left, right, top, bottom, collide (w/px spacer option)   
  * Position   
  * Scale   
  * Rotation   
  * Flip (H/V), Swap, Shuffle? (note: w/ n+ layers selected, locked ones won't flip but unlocked will)
  * Radius   
  * Combine: Add, Subtract, Intersect, Exclude  
 
  5.2.	*Style*   
  * Saved sets (library)
  * Opacity   
  * Blend Mode   
  * Type* (`Popover`?)	   
  * ---Lorem Ipsum   
  * ---Glyph   
  * ---Typeface   
  * ---Weight   
  * ---Size, Letting, Line spacing   
  * ---Align   
  * ---Convert to outline (shape)   
  * Fill*   
  * Stroke*   
  * Drop Shadow*   
  * Inner Shadow* 
  * Unsupported: patterns, gradient?  
  * Adjustment (v2?)
   
  5.3.	*Pages (Layers)*   
  * Creating/Naming (ultra simple)   
  * Re-ordering, groups 
  * Attributes: blending modes, opacity, visibility, lock(ed), color code labeling  
  * ---Types: text, vector, mask/clipping?, pixel, smart  
  *  Copy/Paste layer(s), group(s)  
> **Single click behavior:**  
> on Lock icon does not select the layer  
> on Visibility icon does not select the layer  
> on Layer Icon or Name selects the layer  
> **Double click behavior:**  
> on Lock icon does not select the layer, toggles on/off  
> on Visibility icon does not select the layer, toggles on/off  
> on Name selects the layer and enters layer rename edit mode  
> on Layer Icon selects the layer  
  
  5.4.	*Export (Generate, `Popover`)*   
  * File type and settings (.png, .jpg, .gif, .svg)  
 
  5.5.	* Color Picker (`Popover`)   
  5.6.	* Gradients (`Popover`?)

---

### Workflow and scenario considerations:
* Keyboard shortcuts & Modifiers (Space = Hand, hold down Cmd/Ctrl for longer than 2 seconds reveals shortcuts – toggles icons ala Mailbox)
* Dual monitor workflow
* Import/Place?  One layer from existing PSD or other layer supported file format?
* Cut/copy/paste/Duplicate (within Designshop, from other app to Designshop)
  * Styles
  * Vectors (path, shape)
  * Masks
  * Layer/layer content
* Drag and Drop (within app, os/app -> Designshop)
* Responsive UI based on screen resolution
* ALT tags === tooltips
* Tablet support?
* CSS handling
* File I/O, File format support (bit depth, 3d, etc.)
* Analytics (Highbeam?)
* Low Disk space, Low Memory
* Upper layer limit (Min/Max)
* When Photoshop starts up with a file already open (like when there is a recovered file)
* Different Prefs states (default, modified)
