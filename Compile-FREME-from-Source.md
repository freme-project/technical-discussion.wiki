# Prerequisites

You need

- Java Runtime Edition and Java Development Kit (at least 7)
- Maven
- Git

# Add maven repository credentials

We have a private maven repository. You need to provide username and password for this repository. To do so, please create a file settings.xml with the following content. The location is ~/.m2/settings.xml on linux / mac and USERHOME/.m2/settings.xml on windows systems.
 
```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                  http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <servers>
    <server>
      <id>freme-nexus</id>
      <username>freme-nexus</username>
      <password>j$pN.aig</password>
    </server>
  </servers>
</settings>
```

Now you can git clone any of the Git repositories. Maven will automatically download FREME dependencies from the maven repository. When you push a change to GitHub master branch then the Jenkins server will automatically create a new maven artifact and upload that artifact to Jenkins. So the maven repository always reflects the state of the master branches in the repositories.

# Create Executable jar
```
git clone https://github.com/freme-project/Broker.git
cd Broker
mvn package
```
This creates a jar Broker-***.jar in the folder target/, where *** is the version number.

# Start server
```
cd target
java -jar Broker-0.0.1-SNAPSHOT.jar
````
This starts freme on http://localhost:8080