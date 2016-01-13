* Switch modes
  - insert: i
  - normal: press esc when in insert mode

* Movement
  - left: h
  - down: j
  - up: k
  - right: l
  - ctrl+f: forward one full screen.
  - ctrl+b: back one full screen
  - ctrl+d: forward (down) half screen
  - ctrl+u: back (up) half screen
  - g: start of file
  - G: end of file
  - NG: go to the Nth line
  
* Editing
  - delete character: x
  - delete line: dd
  - join two lines: J
  - undo: u
  - redo: ctrl-r 
  - insert 
    - below line: o
    - above line: O
  - reload file
    - file has no changes: :edit
    - file has changes to discard: :edit!

* Copy/Paste
  - copy a line: yyp
  - copy multiple lines: 
    - select multiple lines: shift + v
    - copy: y
    - paste: p 

* Find
  - /foo : highlights occurrences 
    - n: cycle through matches
    - #: cycle backwards
    - *: cycle forwards 

* Replace
  - :%s/foo/bar/g : replace in all lines 
  - :s/foo/bar/g  : replace in current line

* Move a line
  - dd (delete current line, copy to buffer)
  - p (paste below line with cursor)

* Windows
  - switch between windows: ctrl-w
  - open file: o
  - split current window horizontal: i

* Help
  - shift-h

* vimtutor
  - open link: ctrl-]

* NERDTree
  - create a file: press m for filesystem menu, then a to add a child node

* CommandT
  - display file list: :CommandT
  - refresh file list: <key>Ctrl</key> + <key>F</key> when CommandT is open