# Diagram editor for graphs.
_Using QT and C++, all in a single main.cpp file_

At the top of the window there is a status bar. It shows the current mode, the current node selected, if any, and when creating an edge, the second node selected.

A node is displayed as its label and nothing else. (No circle around it)

A cursor is on screen on startup, centered in screen. This cursor can be moved with arrow keys to navigate the grid. Each arrow key will move in that direction along one grid unit. The cursor will point to a grid intersection. The cursor's shape is a triangle pointing up and to the left.

Each grid square is 100 px by 100 px. When visible, the grid is shown as light-gray dotted lines.

### In normal mode:
_n_ enters node mode.

_e_ enters edge mode.

_g_ toggles visibility of the grid.

### In node mode:
Typing text creates a node at the current grid cursor position. The label of the node is the text typed until the user hits _enter_. Upon the user's typing the first character of the node label, the node appears, and the label is updated as the user enters more characters. If the user hits _Esc_, creation of the node is canceled. If the user hits _Enter_, the node is complete.

While not entering a node label, cursor arrow keys navigate the grid snap points.

If grid cursor is on a node, entering new text renames the current node and Hitting _backspace_ deletes the node.
_escape_ returns back to normal mode.

### In edge mode:

Typing text highlights a node whose label begins with the text typed so far. The characters typed so far show up in a status field at the bottom of the screen. _Enter_ selects the currently highlighted node; then typing more text highlights another node as before. Hitting _Enter_ again draws an edge from the first node to the second node, unless there is one already there. Typing text now, edits the label of the edge, now hitting enter finishes the label.

_escape_ exits edge mode, and returns to normal mode.

- NOTE: Typing in the same node twice makes an edge loop back to itself

## Previous bugs
- Was: Not capturing text input in edge mode
<br> Should be: Capturing text in edge mode

- Was: Status bar was in the middle of the screen
<br> Should be: Status bar should always be flush to the top of the window

- Was: Cursor only appearing in node mode
<br> Should be: Cursor should always be visible

- Was: Trying to initialize class members cursorX and cursorY, but these don't exist.
<br> Should: initialize member called `cursor` with two arguments.

- Was: Trying to create a QPolygonF without calling its constructor.
<br> Should: Create an empty QPolygonF and "stream in" each point with << operator. 
