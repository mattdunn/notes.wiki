* find
  -  files by name: 

    `find . -name "Contr*" -print`

* grep
  - recursively find expression in files

    `grep -irH 'EXPRESSION' *`

* xargs
  - by default, takes input from stdin and executes /bin/echo over each input

* sed
  - replace a string in a file, and back it up

    `sed -i.bak 's/find-me/replaced/' my-file.json`

* du
  - disk usage

    `du -hd 1`

* history expansion
  - last exit code 

    `$?`

  - e.g. refer to first argument of previous command

    `cd !:1`

  - more options in manual:

    `man  -P 'less -p ^HISTORY\ EXPANSION' bash`