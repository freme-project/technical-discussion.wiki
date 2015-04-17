1. Download Sources
``` 
git clone https://github.com/freme-project/Broker.git
git clone https://github.com/freme-project/ConversionServices.git
``` 
2. Create Maven artifacts in local repository. We dont have a Maven repository so you have to create the ConversionServices artifact in order to compile Broker
``` 
    cd ConversionServices
    maven clean install
    cd ../Broker
    maven clean install
``` 
3. Now create the two Maven projects in eclipse. The main executable is in project Broker, class eu.freme.broker.Broker

