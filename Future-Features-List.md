This list of features is not complete and some entries are not valid.

# General

# Broker / REST API

* https connections to broker
* CORS support
* beautiful API URLs
* Pipelining
* Integration tests
* Integrate NIF validator in Broker and test cases to ensure that all in / out NIF is valid
* FREME API key
* Add support for RDF formats N3, NTRIPLES, RDFXML

# Server / Development Infrastructure

* Continuous Integration Server
    * Automatic way to publish FREME binaries
* HTTP Monitoring of FREME live API

# e-Link

* GUI for manipulation with templates?
* Make available the most important datasets from requirement gathering
    * EventMedia - (OK, but the license is not clear).
    * BabelNET (OK, but should be checked by the BC partners - the license restricts commercial usage.)
    * GeoNames (OK)
    * Europeana (OK)
    * Bloomberg - its an API, not dataset.
* Support externalized configuration of templates using text files or a database (OK)
* API endpoint for manipulation with templates (create, read, update, delete)

Filtered out features:

* Linked Data Fragments (LDF) - this is out of the scope of e-Link, LDF is just a Linked Data dataset deployment system. e-Link is using LDF endpoints to access data for enrichment.

# e-Entity

* Domain system: The current idea is that each domain consists of a list of RDF classes. When e-Entity is called with the domain parameter, then only entities that match a class from the domain class list will be retrieved. So the domain is a filter.
* add entityclassifier.eu

# e-Terminology

* Implement first version of e-Terminology

# e-Internationalization

# e-Publishing

* Implement first version of e-Publishing
* We still have to specify the feature set of the first version of e-Publishing
