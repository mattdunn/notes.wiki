- "X" can't be opened because Apple cannot check it for malicious software
  - Resolve by removing the quarantine attribute:
  
    `xattr -d com.apple.quarantine ~/Library/Screen\ Savers/Flying\ Toasters.saver`
