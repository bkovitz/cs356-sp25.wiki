## Ideas to Implement:

- [X] Show current state in UI

- [ ] Show typing while in a new node

- [X] Grid toggleable (Implement this next time!!!)

- [X] Draw the cursor

- [ ] Add mouse dragging

- [X] Comment out outdated features

- [ ] Mouse click moves cursor to the location of the click

- [ ] Implement Node Class:
> - [ ] Typing node label creates a node (Handle general text interaction)
> - [ ] _ctrl + n_ activates node mode
> - [ ] Thoughtfully choose how label creation will function (Overlap Issues, User Interface Design, etc)
> - [ ] Drag node with mouse cursor and grid snapping
> - [ ] Don't ever allow multiple nodes to have the same coordinates
> - [ ] Prevent dragging nodes onto other nodes
> - [ ] Project red shadow when dragging over another node to notify about faulty placement

- [X] _esc_ takes user back to normal mode

- [ ] Implement Edge (Class?):
> - [ ] ctrl + _e_ activates edge mode
> - [ ] Select node by typing the prefix of its label
> - [ ] Show node selection
> - [ ] Tab to more selection among nodes
> - [ ] Select 2nd node
> - [ ] Create edge
> - [ ] Delete edge

- [X] Arrow keys (cursor keys) move the cursor

- [ ] Double check delete node

- [ ] Resize status bar w/ the window (canvas)
> - [ ] Align status bar

- [ ] Window scrolling with keys

## Down the road ideas:
- [ ] Make grid lines always render 1 pixel wide. Scaling for large screens?

## Maybe Ideas?

- [ ] (?) Remove circle (node should be a character not a character in a circle)

- [ ] (?) Clear text input on hitting _esc_

- [ ] (?) Node Class Musings:
> - [ ] _backspace_ to delete characters (?)
> - [ ] Handling _enter_ key to confirm the node (rather than make a newline character) (?)