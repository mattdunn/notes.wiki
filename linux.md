* ack

  - See `ack --help-types` for list of known filetypes

    `ack pattern-to-find --type=ruby`

* du
  - disk usage

    `du -hd 1`

* find
  - files by name

    `find . -name "Contr*" -print`

* grep
  - recursively find expression in files

    `grep -irH 'EXPRESSION' *`

* history expansion
  - last exit code

    `$?`

  - e.g. refer to first argument of previous command

    `cd !:1`

  - more options in manual:

    `man  -P 'less -p ^HISTORY\ EXPANSION' bash`

* nslookup
  - recursively resolve name records for a given domain

    `nslookup domain-name 8.8.8.8`

  - [more options](https://activedirectorypro.com/use-nslookup-check-dns-records/)

* openssl
  - view certificates directly from server

    `openssl s_client -showcerts -servername google.com.au -connect google.com.au:443`

  - convert CER to CRT

    `openssl x509 -inform DER -in NEW_CERT_FILE.cer -out NEW_CERT_FILE.crt`

* scp
  - copy file from local to remote host

    `scp -i ~/.ssh/KEYFILE.pem -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null a-file.txt ec2-user@IP_ADDRESS: a-file.txt`

  - copy directory from local to remote host

    `scp -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -r $(pwd) ec2-user@IP_ADDRESS:/home/ubuntu/`

* sed
  - replace a string in a file, and back it up

    `sed -i.bak 's/find-me/replaced/' my-file.json`

* ssh
  - using PEM file

    `ssh -i .ssh/KEYFILE.pem ec2-user@IP_ADDRESS`

  - execute same commands on multiple machines

  ```
    bash
      export LOTS_OF_IP_ADDRESSES="IP_ADDRESSS_1 IP_ADDRESSS_2 ..."
      for x in $LOTS_OF_IP_ADDRESSES; do
        ssh -i ~/.ssh/KEYFILE.pem -T ec2-user@$x<<'EOL'
          sudo bash
          whoami
          exit
          exit
        EOL
      done
  ```

* xargs
  - by default, takes input from stdin and executes /bin/echo over each input