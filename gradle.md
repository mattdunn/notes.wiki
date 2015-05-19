* View all dependencies of a project

  `gradle :myProject:dependencies`

* View resolution details of a specific dependency

  `gradle :myProject:dependencyInsight --dependency myDependency`

* Skip checking dependencies

  `gradle -a ...`

* Run tasks in parallel and continue on failure

  `gradle assemble --parallel --continue`

* Show info; useful for diagnosing why UP-TO-DATE checks fail

  `gradle -i ...`

* Profile the build and generate a report into buildDir/reports/profile

 `gradle --profile ...`
