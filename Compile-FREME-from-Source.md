# Prerequisites

You need

- Java Runtime Edition and Java Development Kit (at least 7)
- Maven
- Git

# 1. Download Sources
``` 
git clone https://github.com/freme-project/Broker.git
git clone https://github.com/freme-project/ConversionServices.git
git clone https://https://github.com/freme-project/e-Services.git
``` 
# 2. Create Maven artifacts in local repository

We dont have a Maven repository yet so you have to create and install the ConversionServices artifact in your local repository in order to compile Broker.
``` 
cd ConversionServices
mvn clean install
cd ../e-services/e-entity
mvn clean install
cd ../e-link
mvn clean install
cd ../Broker
mvn clean install
```

# 3. Create Executable jar
In broker folder do
```
mvn package
```
This creates a jar Broker-***.jar in the folder target/, where *** is the version number.

# 4. Start server
```
cd target
java -jar Broker-0.0.1-SNAPSHOT.jar
````
This starts freme on http://localhost:8080