* find
  - files by name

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

* ack

  - See `ack --help-types` for list of known filetypes

    `ack pattern-to-find --type=ruby`

* nslookup
  - recursively resolve name records for a given domain 

    `nslookup domain-name 8.8.8.8`

  - [more options](https://activedirectorypro.com/use-nslookup-check-dns-records/)

* openssl
  - view certificates directly from server

    `openssl s_client -showcerts -servername google.com.au -connect google.com.au:443`

  - convert CER to CRT

    `openssl x509 -inform DER -in NEW_CERT_FILE.cer -out NEW_CERT_FILE.crt`