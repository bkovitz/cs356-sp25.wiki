# Diagram editor for graphs.

### In normal mode:
_n_ enters node mode.

_e_ enters edge mode.

Cursor arrow keys navigate the grid snap points.

### In node mode:
Typing text creates a node at the current grid cursor position. The label of the node is the text typed until the user hits _enter_.

While not entering a node label, cursor arrow keys navigate the grid snap points.

If grid cursor is on a node, entering new text renames the current node and Hitting _backspace_ deletes the node.
_escape_ returns back to normal mode.

### In edge mode:

Typing text highlights a node whose label begins with the text typed so far. The characters typed so far show up in a status field at the bottom of the screen. _Enter_ selects the currently highlighted node; then typing more text highlights another node as before. Hitting _Enter_ again draws an edge from the first node to the second node, unless there is one already there. Typing text now, edits the label of the edge, now hitting enter finishes the label.

_escape_ exits edge mode, and returns to normal mode.

- NOTE: Typing in the same node twice makes an edge loop back to itself


