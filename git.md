* create new local branch
  <pre>
  git checkout -b NEW_BRANCH_NAME origin/REMOTE_BRANCH_NAME
  </pre>

* associate local branch with remote
  <pre>
  git branch --set-upstream dev remotes/origin/dev
  </pre>

* list remote branches
  <pre>
  git branch -a
  </pre>

* checkout remote branches
  <pre>
  git checkout REMOTE_BRANCH
  </pre>

* push a local branch to a different remote branch e.g. master
  <pre>
  git push heroku LOCAL_BRANCH:master
  </pre>

* view a stash: 
  <pre>
  gitk stash@{0} or 
  git stash show -p stash@{0}
  </pre>

* clean unstaged files
  <pre>
  git clean -f
  If you want to also remove directories, run git clean -f -d.
  If you just want to remove ignored files, run git clean -f -X.
  If you want to remove ignored as well as non-ignored files, run git clean -f -x
  </pre>

* disable gc prompt in git gui
  <pre>
  git config --global gui.gcwarning false
  </pr>

* update submodules
  <pre>
  git submodule -q foreach git pull -q origin master
  </pre>