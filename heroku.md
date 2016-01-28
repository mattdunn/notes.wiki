- Setup git remotes for different environments (rails in this case)

  ```
  git remote add production git@heroku.com:production.git
  heroku config:set RACK_ENV=staging RAILS_ENV=staging --remote staging
  git remote add staging git@heroku.com:staging.git
  ```

- Deploying to Heroku

  ```
  git push staging master
  git push production master
  ```