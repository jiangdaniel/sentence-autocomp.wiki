We are using the git workflow called [gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

`master` branch keeps track of releases

`develop` branch keeps track of all features

Whenever a feature is to be added, a feature branch of the name `[author first name]/[feature]` (e.g. `daniel/initializer`) should be created off of the `develop` branch.  After a feature is completed, a pull request should be sent from the feature branch to the `develop` branch.

* Each feature branch should be dedicated to exactly one feature
* Each feature branch should pull from the `develop` branch before sending a pull request
* Feature branches should never interact with `master`