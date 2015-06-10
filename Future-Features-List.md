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
* Support more charsets than only UTF-8
* Read input data from URI / support NIF parameter informat
* Filter that filters NIF debug / log triples out of the response. 
* Paging to split large NIF http responses in multiple pages
* Provide synonyms to terms, either in e-Terminology or in e-Link

# Server / Development Infrastructure

* HTTP Monitoring of FREME live API
* HTTP Monitoring of underlying APIs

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
* support for Linked Data Fragments

# e-Entity

* Integration of external knowledge bases and linking to against different knowledge bases
* Domain system: The current idea is that each domain consists of a list of RDF classes. When e-Entity is called with the domain parameter, then only entities that match a class from the domain class list will be retrieved. So the domain is a filter.
* Integrate Entityclassifier.eu
* Add support for additional languages

# e-Terminology

* Implement first version of e-Terminology

# e-Internationalization

# e-Publishing

## Second Prototype
- convert HTML-files to EPUB3
    - input
        - zip-file
            - HTML, CSS, images, video, audio, JavaScript
        - metadata parameters (JSON object)
            - table of contents (JSON object; optional; if not specified we do a best effort to generate TOC)
            - path to cover image in the zip-file.
    - output
        - EPUB-file

## Future Prototype
- convert NIF to HTML (using schema.org)
    - input:
       - NIF
       - encoding parameter for metadata in html: JSON-LD, Microdata, RDFa
    - output
        - HTML-file
        - metadata (using schema.org) in the HTML-file
