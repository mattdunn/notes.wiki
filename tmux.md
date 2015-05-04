* help

  `ctrl-b and ?`

* create named sessions

  `tmux new -s basic`

    - -s names the session basic
    - -d can be added to create new detached session

  `tmux new -s windows -n shell`

    - -n names the window

* detach from session

  `ctrl-b and d`  

    - d == detach

* list sessions

  `tmux list-sessions`

  `tmux ls`

* attach to session

  `tmux attach`

  `tmux attach -t another_session`

* kill session

  `tmux kill-session -t basic`

* create window

  `ctrl-b and c`

* name a window

  `ctrl-b and ,`

* navigate between windows

  `ctrl-b and n`

  - n == next
  - p == previous
  - index == zero-based index of window
  - w == display menu of windows
  - f == find window by name

* close window
  
  `ctrl-b and &`

* working with panes

  `ctrl-b and %`

    - % == split window vertically, starting new session in new pane
    - " == split window horizontally, starting new session in new pane

    - o == cycle between panes
    - arrow keys == cycle between panes in direction specified

* pane layouts

  `ctrl-b and space` cycles through available layouts

    - even-horizontal stacks all panes horizontally, left to right. 
    - even-vertical stacks all panes vertically, top to bottom.
    - main-horizontal creates one larger pane on the top and smaller panes underneath.
    - main-vertical creates one large pane on the left side of the screen, and stacks the rest of the panes vertically on the right.
    - tiled arranges all panes evenly on the screen.

* close pane

  `ctrl-b and X`

* show pane numbers

  `ctrl-b and q`

* command mode

  `ctrl-b and :`

* scrollback

  `ctrl-b and [`

* copy/paste

  [When using this configuration](https://robots.thoughtbot.com/tmux-copy-paste-on-os-x-a-better-future)

  1. Move to the text you want to copy using Vim-like key bindings, i.e., k to move up a line, / to search, etc.
  2. v to start selection
  3. Move to end of text with Vim key-bindings. The selection will be highlighted
  4. y to copy the highlighted/selected text