# Prerequisites

You need

- Java Runtime Edition and Java Development Kit (at least Java 8)
- Maven
- Git

# Add maven repository credentials

We have a private maven repository. You need to provide username and password for this repository. To do so, please create a file settings.xml with the following content. The location is ~/.m2/settings.xml on linux / mac and USERHOME/.m2/settings.xml on windows systems.

Ask @jnehring for the password.
 
```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                  http://maven.apache.org/xsd/settings-1.0.0.xsd">

  <servers>
    <server>
      <id>freme-nexus</id>
      <username>freme-nexus</username>
      <password>password</password>
    </server>    
    <server>
      <id>freme-release</id>
      <username>freme-nexus</username>
      <password>password</password>
    </server>    
  </servers>

</settings>
```

Now you can git clone any of the Git repositories. Maven will automatically download FREME dependencies from the maven repository. When you push a change to GitHub master branch then the Jenkins server will automatically create a new maven artifact and upload that artifact to Jenkins. So the maven repository always reflects the state of the master branches in the repositories.

# Compile a project

To compile any of the projects, use the mvn install command. All dependencies will be downloaded automatically. The FREME artifacts in the maven repository are automatically kept up to date by our continuous integration server. Upon every commit in a master branch it will upload the current SNAPSHOP version to the maven snapshot repository. During the release process the release artifacts are uploaded automatically to the maven release repository.

# Create FREME distribution
```
git clone https://github.com/freme-project/Broker.git
cd Broker
mvn package
```
This creates the FREME distribution in folder target/FREME-VERSION-full/FREME-VERSION/ where VERSION is the version number of FREME.

# Failing unit tests

FREME relies on some external APIs and when these APIs are unavailable then some unit tests might fail. When this is the case then you can skip the tests using the option `-DskipTests=true`, e.g. `mvn install -DskipTests=true`.

# Start server

## Linux

Open a command line in the distribution folder and type:
```
chmod +x bin/start_local.sh
bin/start_local.sh
````

## Windows / Mac
Open distribution folder in command line
```
java -cp "./*:conf" eu.freme.broker.Broker
```
This starts freme on http://localhost:8080

# Create execution environment in IDE

When you want to start the broker in your favourite IDE you create an execution environment that uses the main class `eu.freme.broker.Broker` or `org.springframework.boot.loader.JarLauncher`