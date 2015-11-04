A description of the history store and how to call actions that update it appropriately.

For each document, the history store maintains a list of known past and future history states.  If the state was created within Design Space, the history store captures a snapshot of the `Document` and `DocumentExport` models at that point in time.  When performing an undo/redo to a particular state, if the document is cached it will be loaded into the document store.  Otherwise, in the case of history states created in standard photoshop, or after some failure which caused the history store to be flushed, `updateDocument` is called to obtain a fresh model.


