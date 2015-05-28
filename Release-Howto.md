# Release of a single project

## Normal release (except Broker)

To release a single project (in this example conversion services), you open up the command line and

```
git clone https://github.com/freme-project/ConversionServices.git
cd ConversionServices
mvn release:prepare   # you can answer all questions with default values
mvn release:perform
```

This will
* Increment the version number in pom.xml to release version (e.g. from 0.5-SNAPSHOT to 0.5)
* Create a Git tag (e.g. conversion-0.5) and push it to the GitHub repository
* Build the release artifact and push it to our [maven release repository](http://rv1443.1blu.de/nexus/content/repositories/releases/)
* Increment the version number again to the next SNAPSHOT version (e.g. to 0.6-SNAPSHOT)
* Push the new pom.xml to GitHub master branch
* Build a SNAPSHOT artifact and push the new version to [maven snapshot repository](http://rv1443.1blu.de/nexus/content/repositories/releases/)

Hints
* Please make sure that your working copy is up to date before performing the release and that you have no uncommited changes in your working copy. In the example above this is achieved via git clone. A git pull followed by a git status (which shows a clean working copy without changes) should do the same.
* You might want to setup [passwordless SSH login](https://help.github.com/articles/generating-ssh-keys/) because otherwise this process will ask you several times for your GitHub credentials.

## Release of Broker

In a release version all dependencies have to be release versions also. In general all external dependencies of FREME are release dependencies. The FREME dependencies (e.g. the Broker's depdendency on ConversionServices) is usually a SNAPSHOT dependency. Currently the Broker is the only project that has FREME dependencies.

To release the Broker you have to open Broker's pom.xml and take a look at the dependencies section. You have to change all dependency version numbers from SNAPSHOT to release versions. Then you can perform the same steps as in a normal release. Afterwards update all FREME dependencies to the lastest SNAPSHOT versions again.

# Full release

To perform a full release you release one by one all projects that have code changes since the last release. It is important that you release the broker at last. When you released all projects you have to perform several other steps:

## Install FREME on freme-live

* checkout the release tag
* perform mvn:package
* upload distribution to freme-live
* stop freme, replace freme, start freme

## Update API documentation on freme-live
