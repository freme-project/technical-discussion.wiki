# Prerequisites

To release you need to have installed

* Java
* Maven
* Git

I have problems performing the release on a windows machine due to its simple command line. Therefore I perform the releases on a linux machine. Further I suggest to setup [passwordless SSH login](https://help.github.com/articles/generating-ssh-keys/) because otherwise this process will ask you often for your GitHub credentials.

### Update 3rd party licenses files

Update [the relevant sheet of this table](https://docs.google.com/spreadsheets/d/1j2XPwjRLTjyxFm0ceFf_Ts1tmigZEc-YatAWEaciz8k/edit#gid=397366127) with the [Maven Apache License Util](https://github.com/ArneBinder/MavenApacheLicenseUtil), then manually enhance the added rows. Finally generate the needed files. The exact workflow is discribed [here](https://github.com/ArneBinder/MavenApacheLicenseUtil).

# Release of a single project

## 1. Check and update license headers

All source code files have to include the Apache 2.0 license header. This can be checked easily by

```
mvn license:check
```
If any errors caused by missing license headers occure, the header can be added by
```
mvn license:format
```

Then recheck. If any errors remain, they are probably caused by files with unknown extensions like resource files, for instance. Exclude the files, which do not have to contain the license header, in the configuration area of the license-maven-plugin via <exclude></exclude> in the pom.xml file. Then perform

```
git commit -m "update license headers"
git push origin master
```

To upload the changes to GitHub.

## 2. Remove all snapshot dependencies

In a release we generally use only release dependencies and no snapshot dependencies. So you have to change all snapshot dependencies to release dependencies in `pom.xml` before releasing a project. Then perform

```
git commit -m "remove snapshot dependencies"
git push origin master
```

To upload the changes to GitHub.

## 3. Do the release

To release a single project (in this example conversion services), you open up the command line and

```
git clone https://github.com/freme-project/ConversionServices.git
cd ConversionServices
mvn release:prepare   # you can usually answer all questions with default values
mvn release:perform
```

This will
* Increment the version number in pom.xml to release version (e.g. from 0.5-SNAPSHOT to 0.5)
* Create a Git tag (e.g. conversion-0.5) and push it to the GitHub repository
* Build the release artifact and push it to our [maven release repository](http://rv1443.1blu.de/nexus/content/repositories/releases/)
* Increment the version number again to the next SNAPSHOT version (e.g. to 0.6-SNAPSHOT)
* Push the new pom.xml to GitHub master branch
* Build a SNAPSHOT artifact and push it to [maven snapshot repository](http://rv1443.1blu.de/nexus/content/repositories/releases/)

Hint: Please make sure that your working copy is up to date before performing the release and that you have no uncommited changes in your working copy. In the example above this is achieved via git clone. A git pull followed by a git status (which shows a clean working copy without changes) should do the same.

# Full release

## 1. Release all projects

When a freme project depends on another freme project (e.g. `pipelines` project has a dependency on `ConversionServices`) then you need to release at first the `ConversionServices` project. Then you change the of on `ConversionServices` in `pipelines` pom.xml to the new release version. You can use this order to perform the full release. If you do not need to release a project because nothing has changed since last 

* ConversionServices
* e-Internationalization
* e-Entity
* e-Link
* epublib-parent (releases epublib-tools and epublib-core also)
* e-Publishing
* services
* pipelines

To perform a full release you release one by one all projects that have code changes since the last release. You should release Documentation separately (see below).

## 2. Install FREME on freme-live

* checkout the release tag
* perform mvn:package
* upload distribution to freme-live
* ensure the distribution is located on http://rv1443.1blu.de/freme-distributions/. This should work automatically. If not then manually upload it to rv1443.1blu.de:/var/www/html/freme-distributions/
* install new freme in /opt/freme 
* update the server port in config/application.properties. The port of 0.1 is 8000, 0.2 8001, ...
* add a new line to crontab so the new version is started when the server is rebooted. reboot the server to verfiy this is working.
* update apache proxy redirects in /etc/apache2/sites-available/000-default.conf
    * create a new redirect for the new version. It consists of two lines, one for ProxyPass and one more for ProxyPassReverse
    * update the /current proxy redirect to the new version

## 3. Release of API documentation

The API documentation resides in https://github.com/freme-project/Documentation. To release it you need to perform the following steps. Replace x by the version number of the Documentation.
* change _config.yml to the live version of freme:
    * url: "api.freme-project.eu"
    * apiurl: "/0.x"
    * baseurl: "/doc/0.x"
* change swagger/swagger.yaml to the live version of freme
    * host: "api.freme-project.eu"
    * basePath: "/0.x"
* commit and push the change to GitHub
* `mvn release:prepare` (normally you can answer all questions with the suggested values)
* `mvn release:perform -Dgoals=install` The parameter -Dgoals=install will skip artifact deployment
* Zip the documentation and copy it to freme-dev, folder `/var/www/html/freme-distributions/`
* Copy the documentation to freme-live, folder `/var/www/html/doc/0.x`
* Now the documentation is released. Now you should 
    * update the swagger/swagger.yaml again and change the `host: "api-dev.freme-project.eu` and `basePath: "/current"`. Then git commit and push. 
    * update the _config.yaml again and change the `url: "api-dev.freme-project.eu"` and `apiurl: "/current"` 