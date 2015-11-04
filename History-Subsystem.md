A description of the history store and how to call actions that update it appropriately.

For each document, the history store maintains a list of known past and future history states.  If the state was created within Design Space, the history store captures a snapshot of the `Document` and `DocumentExport` models at that point in time.  When performing an undo/redo to a particular state, if the document is cached it will be loaded into the document store.  Otherwise, in the case of history states created in standard photoshop, or after some failure which caused the history store to be flushed, `updateDocument` is called to obtain a fresh model.

History states can be created by one of three basic patterns:

1. PS initiates a change (such as an on-canvas layer move) in which case we get two events: the specific change event, and a `historyState` event
1. DS initiated "optimistic" change in which the action can, in parallel with calling photoshop, emit a single flux event which is handled by both the document store and the history store
1. DS initiated "non optimistic" change in which the action calls photoshop, and then performs some "query" (eg, resetBounds) to update our model accordingly.  In this case, a generic `newHistoryState` action should be called early to increment the history store, and the PS query should amend that history state when it is processed.

A note about historyState events: We currently receive historyState events for all three cases listed above.  In some cases for scenario 2 and 3, we have lazily relied on the historyState event to "finalize" the history state capture.  For PS reasons, we may soon move away from getting these events if they are a result of an explicit descriptor played through DS.  So, we are trying to phase out these code paths in DS.  This has the added benefit of providing a more positive/declarative workflow; easier to reason what's going on.