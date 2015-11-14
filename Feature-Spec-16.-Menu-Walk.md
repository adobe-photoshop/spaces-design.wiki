[Back to Outline](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-1.-Outline) | [Previous Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-15.-No-Doc) |
[Next Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-17.-Vector-Mask)

### Photoshop CC >  (mac only)
- About Photoshop...: shows splash screen, clicking splash screen dismisses it.   
- Hide Photoshop (Cmd H): hides Photoshop application and sets focus to previous application.  
- Hide Others (Alt Cmd H): hides all other applications on screen.  
- Show All: When Hide Others is in effect, this command is available, otherwise it's greyed out. This command reveals all previously hidden applications.
- Quit Photoshop (Cmd Q): quits the application (will prompt if any docs are unsaved).  
  
### File >  
- New (Cmd/Ctrl + N): creates a new document without a modal dialog. Default will be either the previously chosen document/template or if no previous choice has been made, it will default to iPhone 6 template.  
- New... (Alt + Cmd/Ctrl + N): opens the standard Photoshop modal dialog.  
- New From Template >: lists a set of document presets or templates
- Open... (Cmd/Ctrl + O): standard Photoshop open modal dialog (without new Hello integration)
- Open Recent >: a populated list of most recently opened documents
- Close (Cmd/Ctrl + W): will close the currently active document
- Save (Cmd/Ctrl + S):  will save currently active document. If it has not already been saved, a modal dialog will prompt user for location to save and option to specify name.
- Save As... (Shift + Cmd/Ctrl + S): presents a modal dialog prompting user for location to save and option to specify name.  
- Revert (F12): will return document to a clean, last saved state.  If file has not been saved, this command will be greyed out.  
- Export... (Cmd/Ctrl + E): opens the export dialog (greyed out in no doc state), functions same as clicking on the [Export icon](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-7.-Doc-Header#export-icon) in the [Doc Header](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-7.-Doc-Header).   
- Place Linked... (Cmd/Ctrl + P): opens file place dialog allowing users to select a file to place into the current document as a linked smart object (greyed out in no doc state).  
- Place Embedded... (Shift + Cmd/Ctrl + P): opens file place dialog allowing users to select a file to place into the current document as an embedded smart object (greyed out in no doc state).   
- Package...:  opens file system dialog allowing users to navigate and choose the location in which they want to save out a copy of the currently active document as well as linked smart objects (saved out into a sub-folder).  Original document must be a saved document and contain at least one linked smart object for this command to be enabled.
- Print... (Alt + Shift + Cmd/Ctrl + P): opens standard Photoshop Print dialog.  
- (Win) Quit Photoshop (Cmd Q): quits the application (will prompt if any docs are unsaved).    

### Edit >  
- Undo (Cmd/Ctrl + Z): this is technically the "step backwards" in history standard Photoshop command.  Repeated Undo commands will continue to step back in history and undo your previous edits.  
- Redo (Shift + Cmd/Ctrl + Z):this is technically the "step forwards" in history standard Photoshop command.  Repeated Undo commands will continue to step back in history and undo your previous edits.  
- Cut (Cmd/Ctrl + X):  (issue #1524) Doesn't do what it should.  Doesn't cut anything.
- Copy (Cmd/Ctrl + C): will copy whatever is selected onto the clipboard and make it available for the Paste command (text in input fields, layers, groups, artboards, on-canvas text in edit mode, etc).  
- Paste (Cmd/Ctrl + V): will paste whatever is on the clipboard into existing or new documents (test other apps or copying in Design Space and pasting in standard Photoshop)  
- Delete (Delete/Backspace): will delete any selected layer(s)/group(s)/artboard(s) UNLESS it is the last layer in the document.  
- Select All (Cmd/Ctrl + A): selects everything on the currently active document (all layers in layers panel should be highlighted indicating selection).  
- Deselect  (Shift + Cmd/Ctrl + A): deselects everything, no layer should be selected in layers panel or on-canvas.  
- Copy Layer Style (Alt + Cmd/Ctrl + C):  
- Paste Layer Style (Alt + Cmd/Ctrl + V):  
- Search (Cmd/Ctrl + F): opens the search dialog, same functionality as the [Search icon](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-7.-Doc-Header#search-icon) in the [Doc Header](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-7.-Doc-Header).    
- (Mac) Start Dictation...: has nothing to do with Design Space (Mac OS thingy, just ignore).  
  
### Layer >  
- Combine > Union:  
- Combine > Subtract:  
- Combine > Intersect:  
- Combine > Difference:  
- Transform > Rotate 180˚:  
- Transform > Rotate Left:
- Transform > Rotate Right:  
- Duplicate Selection (Cmd/Ctrl + J):  
- Create New Artboard (Cmd/Ctrl + B):  
- New Artboard >:  
  
### Arrange >  
- Distribute Objects > Horizontally:  
- Distribute Objects > Vertically:
- Align Objects > Left:  
- Align Objects > Center:  
- Align Objects > Right:  
- Align Objects > Top:  
- Align Objects > Middle:  
- Align Objects > Bottom:  
- Flip Horiztonal (Cmd/Ctrl + /):  
- Flip Vertical (Alt + Cmd/Ctrl + /):  
- Swap Position (Alt + Shift + Cmd/Ctrl + /):  
- Show (Cmd/Ctrl + ,):  
- Hide (Alt + Cmd/Ctrl + ,):  
- Lock (Cmd/Ctrl + L):  
- Unlock (Alt + Cmd/Ctrl + L):  
- Group (Cmd/Ctrl + G):  
- Ungroup (Shift + Cmd/Ctrl + G):  
- Bring to Front (Shift + Cmd/Ctrl + ]):  
- Bring Forward (Cmd/Ctrl + ]):  
- Send Backward (Cmd/Ctrl + [):  
- Send to Back (Shift + Cmd/Ctrl + [):  
  
### View >  
- Zoom In (Cmd/Ctrl + +):  
- Zoom Out (Cmd/Ctrl + -):  
- Fit to Window (Cmd/Ctrl + 0):  
- Actual Size (Cmd/Ctrl + 1):  
- Zoom to Selection (Cmd/Ctrl + 2):  
- Center Selection (Cmd/Ctrl + 3):  
- Show Guides (Cmd/Ctrl + ;):
- Show Smart Guides (Alt + Shift + Cmd/Ctrl + ;):  
- Clear Guides:  
  
### Window >  
- Return to Standard Photoshop (mac- Ctrl + Cmd + \`)(win- Alt + Ctrl + \`): 
- Pin Toolbar:  
- Single-Column Mode:  
- Next Document (Cmd/Ctrl + `):  
- (Win) Minimize (Ctrl + M):  
- Previous Document: 
- _Open Document List_: this is a list that will dynamically populate based on files you have open.  The file names of the open files will appear in this list. Clicking on one of them will set that document to be the active frontmost document.  
  
### Help >  
- (Mac) Search:  OS specific search tool that shows menu commands containing key words you search.  
- (Win) About Photoshop...: shows splash screen, clicking splash screen dismisses it.  
- Design Space Help: external link to [Design Space Help pages](https://helpx.adobe.com/photoshop/using/designspace.html)  
- Design Space Forum: external link to the [Adobe Design Space User Forums](https://forums.adobe.com/community/photoshopdesignspace)  
- Design Space on Twitter: external link to Design Space's twitter feed - [psdesign](https://twitter.com/psdesign)  
- Keyboard Shortcuts: opens a dialog showing the most important sub-set of keyboard shortcuts specific to Design Space (other shortcuts and modifiers are also listed throughout these [Feature Specs](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-1.-Outline)).  
- Design Space Introduction: brings up the introduction dialog consisting of 8 screens for new users to navigate through.  This dialog only comes up the very first time you enter Design Space (or whenever you delete your preferences) but you can access it anytime via this command.  
  
[Back to Outline](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-1.-Outline) | [Previous Spec](https://github.com/adobe-photoshop/spaces-design/wiki/Feature-Spec-15.-No-Doc)