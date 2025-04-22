Upcoming tasks as of 4/22/2025:

Creating nodes:
* 'n':
  * Creates node at current location if current location is empty
  * Edits node at current location has a node
  * Either way, user enters single-line text-editing mode.

Deleting nodes:
* Del:
  * Deletes node at current location, if any

Undo:
* Ctrl-Z:
  * Undoes last create
    * Leave cursor where it was after the last create?
  * Undoes last edit
    * Leave cursor where it was after the last edit?
  * Undoes last delete
    * Leave cursor at location of deleted node?

Creating edges:
* 'e':
  * Textual keystrokes select a (possibly) different node than where the cursor is
    * Cursor moves as you type, to indicate which node is selected
  * Hit Enter to select that node as the first
  * Same selection process for second node
  * Hit Enter to draw the edge
  * Hit Esc to abort

Deleting edges:
* How do we want to do this?
  * Tab through edges?

Undoing edge actions:
* Ctrl-Z:
  * Undo edge creation
  * Undo edge deletion

Node mode:
* Show typing while in a new node
  * Finish creating the node