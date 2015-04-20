**Prerequisites**

You need

- Java Runtime Edition and Java Development Kit (at least 7)
- Maven
- Git

**1. Download Sources**
``` 
git clone https://github.com/freme-project/Broker.git
git clone https://github.com/freme-project/ConversionServices.git
``` 
**2. Create Maven artifacts in local repository**

We dont have a Maven repository yet so you have to create and install the ConversionServices artifact in your local repository in order to compile Broker.
``` 
cd ConversionServices
mvn clean install
cd ../Broker
mvn clean install
``` 
**3 Create the two Maven projects in your favorite IDE**

The main executable is in project Broker, class eu.freme.broker.Broker. When the main class is launched, a web server will listen at http://localhost:8080 . Right now the REST API consists of only one dummy endpoint:
```
http://localhost:8080/e-translate/tilde?input=my%20text%20to%20translate
```