* [zsh git aliases](https://github.com/robbyrussell/oh-my-zsh/wiki/Plugin:git)

* create new local branch
  <pre>
  git checkout -b NEW_BRANCH_NAME origin/REMOTE_BRANCH_NAME
  </pre>

* push new local branch to remote (and setup tracking)
  <pre>
  git push -u origin NEW_BRANCH_NAME
  </pre>

* delete local branch
  <pre>
  git branch -D BRANCH_NAME
  </pre>

* delete remote branch
  <pre>
  git push origin --delete BRANCH_NAME
  </pre>

* associate local branch with remote
  <pre>
  git branch --set-upstream dev remotes/origin/dev
  </pre>

* adding upstream remote to an existing repository
  <pre>
  git remote add origin git@github.com:my-repo.git
  git branch --set-upstream master origin/master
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

* revert multiple commits in a single commit
  <pre>
  git revert sha1 sha2 --no-commit 
  git commit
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
  </pre>

* update submodules
  <pre>
  git submodule -q foreach git pull -q origin master
  </pre>

* Before submitting pull requests from forked repositories, its a good practice to update the forked repository with any commits from the upstream repository.

    * Updating master branch in forked repository from upstream repository
      <pre>
      git remote add upstream  URI_FOR_UPSTREAM_REPO  # the upstream repository is the repository that the fork was originally created from
      git fetch upstream
      git checkout master
      git merge upstream/master
      git push origin master
      </pre>
    * Updating a branch in a forked repository
      <pre>
      git checkout BRANCH_NAME
      git rebase master
      git push --force #force is needed if any commits on branch have previously been pushed
      </pre>

* creating a tag
  <pre>
  git tag -a TAG_NAME -m "some message"
  </pre>

* pushing a tag upstream
  <pre>
  git push --tags
  </pre>

* delete the last commit
  <pre>
  git reset --hard HEAD~1
  </pre>

* search history for a string (more [here](https://stackoverflow.com/questions/4468361/search-all-of-git-history-for-a-string#4472267))
  <pre>
  git log -S SEARCH_STRING
  </pre>