* create new local branch
  `git checkout -b NEW_BRANCH_NAME origin/REMOTE_BRANCH_NAME`

* associate local branch with remote
  `git branch --set-upstream dev remotes/origin/dev`

* push a local branch to a different remote branch e.g. master
  `git push heroku LOCAL_BRANCH:master`

* view a stash: 
  `gitk stash@{0}` or `git stash show -p stash@{0}`