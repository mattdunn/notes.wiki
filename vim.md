* Switch modes
  - insert: <kbd>i</kbd>
  - normal: press <kbd>esc</kbd> when in insert mode

* Movement
  - left: <kbd>h</kbd>
  - down: <kbd>j</kbd>
  - up: <kbd>k</kbd>
  - right: <kbd>l</kbd>
  - forward one full screen: <kbd>ctrl</kbd> + <kbd>f</kbd>
  - back one full screen: <kbd>ctrl</kbd> + <kbd>b</kbd> 
  - forward (down) half screen: <kbd>ctrl</kbd> + <kbd>d</kbd>
  - back (up) half screen: <kbd>ctrl</kbd> + <kbd>u</kbd>
  - start of file: <kbd>g</kbd>
  - end of file: <kbd>G</kbd>
  - go to the Nth line: <kbd>NG</kbd> 
  
* Editing
  - delete character: <kbd>x</kbd>
  - delete line: <kbd>dd</kbd>
  - join two lines: <kbd>J</kbd>
  - undo: <kbd>u</kbd>
  - redo: <kbd>ctrl</kbd> - <kbd>r</kbd> 
  - insert 
    - below line: <kbd>o</kbd>
    - above line: <kbd>O</kbd>
  - reload file
    - file has no changes: :edit
    - file has changes to discard: :edit!

* Copy/Paste
  - copy a line: <kbd>y<kbd/> + <kbd>y<kbd/> + <kbd>p<kbd/>
  - copy multiple lines: 
    - select multiple lines: <kbd>shift</kbd> + <kbd>v</kbd>
    - copy: <kbd>y</kbd>
    - paste: <kbd>p</kbd>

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
  - refresh file list: <kbd>Ctrl</kbd> + <kbd>F</kbd> when CommandT is open