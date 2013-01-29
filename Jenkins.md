Tau Labs uses a [Jenkins](http://jenkins.taulabs.org:8080/) server to provide [Continuous Integration](http://en.wikipedia.org/wiki/Continuous_integration)(CI) services for the project.

# Interacting with Jenkins via GitHub pull requests #

Jenkins listens to all comments posted in [pull requests](https://github.com/TauLabs/TauLabs/pulls).

Admins can ask Jenkins to perform various tasks by using the following commands:
* `add to whitelist`
  * This adds the owner of the pull request to the Jenkins whitelist so this and future pull requests will be auto-built and tested by Jenkins.
* `ok to test`
  * This tells Jenkins that this pull request is OK to build and test whenever new code is pushed.
* `test this please`
  * This triggers Jenkins to build and retest this pull request against the latest `next` branch.

