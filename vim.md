* Switch modes
  - insert: <kbd>i</kbd>
  - normal: press <kbd>esc</kbd> when in insert mode

* Movement
  - left: <kbd>h</kbd>
  - down: <kbd>j</kbd>
  - up: <kbd>k</kbd>
  - right: <kbd>l</kbd>
  - forward one word: <kbd>w</kbd>
  - back one word: <kbd>b</kbd>
  - forward one full screen: <kbd>ctrl</kbd> + <kbd>f</kbd>
  - back one full screen: <kbd>ctrl</kbd> + <kbd>b</kbd> 
  - forward (down) half screen: <kbd>ctrl</kbd> + <kbd>d</kbd>
  - back (up) half screen: <kbd>ctrl</kbd> + <kbd>u</kbd>
  - start of file: <kbd>g</kbd>
  - end of file: <kbd>G</kbd>
  - go to the Nth line: <kbd>NG</kbd> 
  
* Editing
  - delete character: <kbd>x</kbd>
  - delete line: <kbd>d</kbd> + <kbd>d</kbd>
  - join two lines: <kbd>J</kbd>
  - undo: <kbd>u</kbd>
  - redo: <kbd>ctrl</kbd> + <kbd>r</kbd> 
  - insert 
    - below line: <kbd>o</kbd>
    - above line: <kbd>O</kbd>
  - reload file
    - file has no changes: :edit
    - file has changes to discard: :edit!

* Copy/Paste
  - copy a line: <kbd>y</kbd> + <kbd>y</kbd> + <kbd>p</kbd>
  - copy multiple lines: 
    - select multiple lines: <kbd>shift</kbd> + <kbd>v</kbd>
    - copy: <kbd>y</kbd>
    - paste: <kbd>p</kbd>

* Find
  - highlight occurrences: /foo
    - cycle through matches: <kbd>n</kbd> 
    - cycle backwards: <kbd>#</kbd> 
    - cycle forwards: <kbd>*</kbd>

* Split
  - split and open new file: :split filename

* Replace
  - replace in all lines: :%s/foo/bar/g
  - replace in current line: :s/foo/bar/g
  - [replace at start and end of line](http://stackoverflow.com/questions/3218789/adding-characters-at-the-start-and-end-of-each-line-in-a-file)

* Move a line
  - delete current line, copy to buffer: <kbd>d</kbd> + <kbd>d</kbd> 
  - paste below line with cursor: <kbd>p</kbd> 

* Windows
  - switch between windows: <kbd>ctrl</kbd> + <kbd>w</kbd>
  - open file: <kbd>o</kbd>
  - split current window horizontal: <kbd>i</kbd>

* Help
  - <kbd>shift</kbd> + <kbd>h</kbd>

* vimtutor
  - open link: <kbd>ctrl</kbd> + <kbd>]</kbd>

* NERDTree
  - create a file: press <kbd>m</kbd> for filesystem menu, then <kbd>a</kbd> to add a child node

* CommandT
  - display file list: :CommandT
  - refresh file list: <kbd>ctrl</kbd> + <kbd>f</kbd> when CommandT is open