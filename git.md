* create new local branch
  `git checkout -b NEW_BRANCH_NAME origin/REMOTE_BRANCH_NAME`

* associate local branch with remote
  `git branch --set-upstream dev remotes/origin/dev`

* push a local branch to a different remote branch e.g. master
  `git push heroku LOCAL_BRANCH:master`

* view a stash: 
  `gitk stash@{0}` or `git stash show -p stash@{0}`

* clean unstaged files
  `git clean -f
  If you want to also remove directories, run git clean -f -d.
  If you just want to remove ignored files, run git clean -f -X.
  If you want to remove ignored as well as non-ignored files, run git clean -f -x`

* disable gc prompt in git gui
 `git config --global gui.gcwarning false`