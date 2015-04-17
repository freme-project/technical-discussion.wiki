**Prerequisites**

You need

- Java Development Kit (at least 7)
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
**3 Create the two Maven projects in your facorite IDE**

The main executable is in project Broker, class eu.freme.broker.Broker

