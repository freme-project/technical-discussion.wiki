* [General](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#general)
* [e-Translation](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#tilde-e-translation)
* [e-Entity](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#e-entity)
  * [Entity recognition and linking resource](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#user-content-entity-recognition-and-linking-resource)
  * [Datasets manipulation resource](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#user-content-datasets-manipulation-resource)
  * [Examples of usage](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#user-content-examples)
* [e-Link](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#e-link)
  * [Enrichment resource](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#user-content-enrichment-resource)
  * [Templates manipulation resource](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#user-content-templates-manipulation-resource)
  * [Available templates](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#user-content-available-templates)
* [e-Publishing](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#e-publishing)
* [e-Terminology](https://github.com/freme-project/technical-discussion/wiki/Broker-API-Calls#tilde-e-terminology)

# General

This section defines the default parameter set for all FREME e-Services. The parameters have a long and a short form. If both are set, the long form overrides the short form. The API follows the most important points from [NIF API specifications](http://persistence.uni-leipzig.org/nlp2rdf/specification/api.html). All FREME api endpoints accept only HTTP POST requests, however, there are exceptions for some services.

Please note that all parameters submitted via the URLs query string need to be URL encoded according to [RFC 3986](https://tools.ietf.org/html/rfc3986).

* input (short form: i):
    * input of the e-Service in plaintext or nif
    * No default
    * Depends on informat and intype
* informat (short form: f):
    * format of input parameter.
    * possible values
        * text (plaintext)
        * text/turtle (default), short form: turtle
        * application/json+ld, short form: json-ld
        * application/n-triples, short form: n-triples
        * application/rdf+xml, short form: rdf-xml
        * text/n3, short form: n3
* outformat (short form: o):
    * output format
    * possible values
        * text/turtle (default), short form: turtle
        * application/json+ld, short form: json-ld
        * application/n-triples, short form: n-triples
        * application/rdf+xml, short form: rdf-xml
        * text/n3, short form: n3
* prefix (short form: p)
    * Controls the url of rdf resources generated from plaintext. Has default value "http://freme-project.eu/"

The following header values are used by all FREME e-Services
* Accept
    * possible values
        * turtle for text/turtle (default)
        * json-ld for application/json+ld
        * n-triples for application/n-triples
        * rdf-xml for application/rdf+xml
        * n3 for text/n3
    * When parameter outformat is set then the Accept header is not used by FREME api
* Content-Type
    * possible values
        * text (plaintext)
        * text/turtle (default), short form: turtle
        * application/json+ld, short form: json-ld
        * application/n-triples, short form: n-triples
        * application/rdf+xml, short form: rdf-xml
        * text/n3, short form: n3
    * When parameter informat is set then the Content-Type header is not used by FREME api    


***


# Tilde e-Translation

Tilde e-Translate has endpoint http://api-dev.freme-project.eu/current/e-translation/tilde.
Parameters can be submitted via URL or via form-data post body. A list of available language pairs is [here](https://services.tilde.com/translationsystems).
* source-lang: source language, e.g. "de" or "en". This control right now only the annotation in NIF. The source language for translation is currently controlled by translation-system-id
* target-lang: target language, e.g. "de" or "en". This control right now only the annotation in NIF. The target language for translation is currently controlled by translation-system-id
* domain: currently not used

Example call for local broker: POST http://api-dev.freme-project.eu/current/e-translation/tilde?input=hello+world&informat=text&source-lang=en&target-lang=de


***


# e-Entity
The service has base URI `http://api-dev.freme-project.eu/current/e-entity/{engine-name}.

The service offers two endpoint resources:

### Entity recognition and linking resource
http://api-dev.freme-project.eu/current/e-entity/{engine-name}/documents/ - for performing entity recognition and linking.

Usage: `POST` on http://api-dev.freme-project.eu/current/e-entity/{engine-name}/documents/

#### Parameters

Following set of parameters are supported:

* `input`: plain text sent as value of the `input` parameter (part of the URL). Short form is `i`.
* `informat`: determines in which format the input is given. Short form is `f`.
* `outformat`: The format in which the output is serialized. Short form is `o`.
* `prefix`: The prefix, which the NIF implementation MUST use to create and parse URIs. Unused optional dummy parameter. Short form is `p`.
* `language`: en/de/nl/fr/it/es (according to the supported languages by NER engine)

The service also accepts text sent as NIF document. The text of the `nif:isString` property (attached to the `nif:Context` document) will be used for processing.

The API currently supports two engines for entity recognition and linking. The DBpedia Spotlight implementation (`dbpedia-spotlight`) and FREME NER (`freme-ner`).

The specific parameters of the `DBpedia Spotlight` are as follows:

* `confidence`: specific parameter for the DBpedia Spotlight NER system. It is an optional parameter with default value set to 0.3.

The specific parameters of the `FREME NER` are as follows:

* `dataset`: a mandatory parameter which indicates the dataset used for entity linking which includes list of entities and associated labels.

### Datasets manipulation resource
This resource is used to submit (create), update and list all datasets which are used by the FREME NER system while performing entity linking.

URI http://api-dev.freme-project.eu/current/e-entity/freme-ner/datasets/{dataset-name}

#### Parameters

Following set of parameters are supported:

* `name`: proposed dataset name. It can be considered as ID for the dataset. It should include only numbers, letters and should NOT include white spaces.
* `language`: language of the labels in the dataset. The parameter is optional. If the parameter is not specified, all labels without language tag will be used while performing linking. At the moment only following languages are supported - FREME NER (`en/de/fr/es/it`), DBpedia Spotlight (`en`).
* `format`: RDF serialization format of the dataset.
* `properties`: an optional parameter which lists RDF properties which hold the entity names (labels). This list of labels will be considered as names for the entities. An example of such property is http://www.w3.org/TR/skos-reference#prefLabel or http://www.w3.org/2000/01/rdf-schema#label. By default, the skos:prefLabel, skos:altLabel and rdfs:label are considered. eg. properties=http://www.w3.org/TR/skos-reference#prefLabel,http://www.w3.org/2000/01/rdf-schema#label

#### Submit/create a dataset
To create a dataset use the POST method, set the `name` and `language` parameter, and submit the dataset in SKOS format which includes `prefLabel`, `altLabel` or `label` properties (unless the param properties is explicitly set).

`POST http://api-dev.freme-project.eu/current/e-entity/freme-ner/datasets/?name={dataset-name}&language={lang}`
data: RDF (SKOS) document

Note: if a dataset with such name exist, a `409 Conflict` HTTP status code will be returned.

#### List all available datasets
Lists all available datasets available for entity linking.

`GET http://api-dev.freme-project.eu/current/e-entity/freme-ner/datasets/`

#### Get info about a specific dataset
Lists all available datasets available for entity linking.

`GET http://api-dev.freme-project.eu/current/e-entity/freme-ner/datasets/{dataset-name}`

#### Update a dataset
Update a dataset with new data.

`PUT http://api-dev.freme-project.eu/current/e-entity/freme-ner/datasets/{dataset-name}?language={lang}`
data: RDF (SKOS) document

***

### Examples:

#### Examples for DBpedia Spotlight:

    curl -v "http://api-dev.freme-project.eu/current/e-entity/dbpedia-spotlight?confidence=0.3&informat=text&input=This+is+Germany." -H "Accept: text/turtle"

    curl -v "http://api-dev.freme-project.eu/current/e-entity/dbpedia-spotlight?confidence=0.3&informat=text&input=This+is+Germany." -H "Accept: application/json+ld"

    curl -X POST -d @../src/main/resources/data/data.ttl "http://api-dev.freme-project.eu/current/e-entity/dbpedia-spotlight/?confidence=0.3" -H "Content-Type: text/turtle" -H "Accept: text/turtle"

#### Examples for FREME NER:

While playing with the examples for manipulation with the datasets you can use the [toy dataset](https://github.com/freme-project/e-Entity/blob/master/src/main/resources/data/small-dataset.nt) or the [ONLD dataset](http://freme.aksw.org/datasets/ONLD-clean.nt).

Example 1. Submit a dataset which will be used for entity linking.

    curl -vL -X POST "http://api-dev.freme-project.eu/current/e-entity/freme-ner/datasets?language=en&name=mydataset&informat=n-triples" -d @small-dataset.nt

Example 2. Check the list of all available datasets which can be used for entity linking.

    curl -vL "http://api-dev.freme-project.eu/current/e-entity/freme-ner/datasets"

Example 3. Perform **English** entity recognition and linking with a specified dataset **mydataset** and directly sent text.

    curl -v "http://api-dev.freme-project.eu/current/e-entity/freme-ner/documents?&informat=text&language=en&dataset=mydataset&input=Milan+Dojchinovski+and+Nilesh+are+working+for+INFAI." -H "Accept: text/turtle"

Example 4. Perform **English** entity recognition and linking with a specified dataset **mydataset** and text send as part of a NIF document.

    curl -v "http://api-dev.freme-project.eu/current/e-entity/freme-ner/documents?informat=turtle&language=en&dataset=mydataset" -H "Accept: text/turtle" -d @test-freme-ner.ttl -H "Content-Type:"

Example 5. Perform **German** entity recognition and linking with a specified dataset **dbpedia** and text send as part of a NIF document. The NIF document used in the example can be found [here](https://github.com/freme-project/e-Entity/blob/master/src/main/resources/data/test-freme-ner-de.ttl).

    curl -v "http://api-dev.freme-project.eu/current/e-entity/freme-ner/documents?language=de&dataset=dbpedia" -H "Accept: text/turtle" -d @test-freme-ner-de.ttl -H "Content-Type: text/turtle"

***


# e-Link

The service has base URI `http://api-dev.freme-project.eu/current/e-link/`. Its core functionality is that it accepts NIF document (with annotated entities) and performs enrichment with pre-defined templates.

The e-Link service defines two endpoints: 1) enrichment and 2) manipulation with templates.

## Template in JSON
    {
        "templateId":"1",
        "query":"here goes the CONSTRUCT SPARQL query",
        "endpoint":"here goes the SPARQL endpoint. E.g., http://dbpedia.org/sparql/"
    }
## Template in Turtle
    <http://www.freme-project.eu/data/templates/1>
        a       <http://www.freme-project.eu/ns#Template> ;
        <http://www.freme-project.eu/ns#templateId>
                "1" ;
        <http://www.freme-project.eu/ns#endpoint>
                "here goes the SPARQL endpoint. E.g., http://dbpedia.org/sparql/" ;
        <http://www.freme-project.eu/ns#query>
                "here goes the CONSTRUCT SPARQL query" .

Note: when submitting template for creation, there is no need to specify its ID.

## Enrichment resource

URI http://api-dev.freme-project.eu/current/e-link/documents/

Usage: `POST` on http://api-dev.freme-project.eu/current/e-link/documents/

Following set of parameters are supported:

* `templateid`: the ID of the template to be used for enrichment
* `informat`: specifies in what format the data sent for enrichment is. Short form is `f`.
* `outformat`: specifies in what format the enriched data should be returned. Short form is `o`.

`Accept` and `Content-Type` headers are also considered and implemented. Note that the `informat` and `outformat` parameters have higher priority then the `Accept` and `Content-Type` headers.

**User defined params** feature: The templates contain "fields" marked between three at-signs @@@field-name@@@. If a user, while calling the enrichment endpoint specifies an "unknown" parameter (not from the list above), then the values of that "unknown" parameters will be used to replace with the corresponding "field" in the query template.

Example:

    curl -X POST -d @data.ttl "http://api-dev.freme-project.eu/current/e-link/documents?outformat=turtle&templateid=1" -H "Content-Type: text/turtle"

## Templates manipulation resource

URI http://api-dev.freme-project.eu/current/e-link/templates/{template-id}

### Create template

Creates an enrichment template.

Usage: `POST` on http://api-dev.freme-project.eu/current/e-link/templates/

Supported parameters:

* `informat`: specifies in what format the template is sent. In addition to the supported formats by the broker, JSON is also supported. Short form is `f`.
* `outformat`: specifies in what format the created template should be returned. In addition to the supported formats by the broker, JSON is also supported. Short form is `o`.

`Accept` and `Content-Type` headers are also considered and implemented. Note that the `informat` and `outformat` parameters have higher priority then the `Accept` and `Content-Type` headers.

Example:

    curl -X POST -d @template.json "http://api-dev.freme-project.eu/current/e-link/templates/" -H "Content-Type: application/json" -H "Accept: application/json" -v

### Update template

Updates an enrichment template with specified id. The new data is submitted as body of a PUT request.

Usage: `PUT` on http://api-dev.freme-project.eu/current/e-link/templates/{template-id}

Supported parameters:

* `informat`: specifies in what format the template is sent. In addition to the supported formats by the broker, JSON is also supported. Short form is `f`.
* `outformat`: specifies in what format the created template should be returned. In addition to the supported formats by the broker, JSON is also supported. Short form is `o`.

`Accept` and `Content-Type` headers are also considered and implemented. Note that the `informat` and `outformat` parameters have higher priority then the `Accept` and `Content-Type` headers.

Example:

    curl -X PUT -d @template.json "http://api-dev.freme-project.eu/current/e-link/templates/5" -H "Content-Type: application/json" -H "Accept: application/json" -v

### Remove template

Removes a template with specified id.
Usage: `DELETE` on http://api-dev.freme-project.eu/current/e-link/templates/{template-id}

Upon successful removal status code `204 No Content` is returned.

Example:

    curl -v -X DELETE "http://api-dev.freme-project.eu/current/e-link/templates/10"

### List all available templates

Returns list of all templates in a specified format.

Usage: `GET` on http://api-dev.freme-project.eu/current/e-link/templates/

Supported parameters:

* `outformat`: specifies in what format the templates should be returned. In addition to the supported formats by the broker, JSON is also supported. Short form is `o`.

`Accept` header is also considered and implemented. Note that the `outformat` parameter have higher priority then the `Accept`. 

Example:

    curl -v http://api-dev.freme-project.eu/current/e-link/templates/

### Get one specific template

Returns one specific template in a specified format.

Usage: `GET` on http://api-dev.freme-project.eu/current/e-link/templates/{template-id}

Supported parameters:

* `outformat`: specifies in what format the templates should be returned. In addition to the supported formats by the broker, JSON is also supported.  Short form is `o`.

`Accept` header is also considered and implemented. Note that the `outformat` parameter have higher priority then the `Accept` header.

Example:

    curl -v http://api-dev.freme-project.eu/current/e-link/templates/1

#### Examples:

#### Available templates:
**Template id**: 1

**Dataset**: DBpedia

**Description:** enriches named entities in the input document with a list of museums close to that entity. The template is executed for every named entity in the input document.
##### SPARQL endpoint http://dbpedia.org/sparql
    PREFIX dbpedia: <http://dbpedia.org/resource/>
    PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
    CONSTRUCT {
        ?museum <http://xmlns.com/foaf/0.1/based_near> <@@@entity_uri@@@> .
    }
    WHERE {
        <@@@entity_uri@@@> geo:geometry ?citygeo .
        ?museum rdf:type <http://schema.org/Museum> .
        ?museum geo:geometry ?museumgeo .
        FILTER (<bif:st_intersects>(?museumgeo, ?citygeo, 10))
    } LIMIT 10

Example data for enrichment can be downloaded from [here](https://github.com/freme-project/e-Link/blob/master/src/main/resources/data/test-for-template-1.ttl).

Test query:

    curl -v -X POST -d @test-for-template-1.ttl "http://api-dev.freme-project.eu/current/e-link/documents/?outformat=turtle&templateid=1" -H "Content-Type: text/turtle"


***


**Template id**: 2

**Dataset**: DBpedia live

**Description:** enriches named entities in the input document with a list of events close to that entity. The template is executed for every named entity in the input document.
##### SPARQL endpoint http://live.dbpedia.org/sparql
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
    CONSTRUCT {
        ?event <http://dbpedia.org/ontology/place> <@@@entity_uri@@@> .
    }
    WHERE {
        ?event rdf:type <http://dbpedia.org/ontology/Event> .
        ?event <http://dbpedia.org/ontology/place> <@@@entity_uri@@@> .
    } LIMIT 10

Example data for enrichment can be downloaded from [here](https://github.com/freme-project/e-Link/blob/master/src/main/resources/data/test-for-template-2.ttl).

Test query:

    curl -v -X POST -d @test-for-template-2.ttl "http://api-dev.freme-project.eu/current/e-link/documents/?outformat=turtle&templateid=2" -H "Content-Type: text/turtle"


***


**Template id**: 3

**Dataset**: GeoKnow

**Description:** Enrich place with longitude and latitude coordinates fetched form the GeoKnow database.

##### SPARQL endpoint http://factforge.net/sparql
    PREFIX geo-pos: <http://www.w3.org/2003/01/geo/wgs84_pos#>
    CONSTRUCT {
        <@@@entity_uri@@@> geo-pos:lat ?long .
        <@@@entity_uri@@@> geo-pos:lat ?lat .
    }
    WHERE {
        <@@@entity_uri@@@/> geo-pos:lat ?lat .
        <@@@entity_uri@@@/> geo-pos:long ?long .
    }

Example data for enrichment can be downloaded from [here](https://github.com/freme-project/e-Link/blob/master/src/main/resources/data/test-for-template-3.ttl).

Test query:

    curl -v -X POST -d @test-for-template-3.ttl "http://api-dev.freme-project.eu/current/e-link/documents/?outformat=turtle&templateid=3" -H "Content-Type: text/turtle"


***


**Template id**: 4

**Dataset**: Linked Geo Data

**Description:** Retrieve all bakeries 10km close to a place.
##### SPARQL endpoint http://linkedgeodata.org/vsnorql
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX ogc: <http://www.opengis.net/ont/geosparql#>
    PREFIX geom: <http://geovocab.org/geometry#>
    PREFIX lgdo: <http://linkedgeodata.org/ontology/>
    CONSTRUCT {
        ?s <http://xmlns.com/foaf/0.1/based_near> <@@@entity_uri@@@> .
    } WHERE {
        ?s
            a lgdo:Bakery ;
            geom:geometry [ ogc:asWKT ?sg ] .
        ?a
            owl:sameAs <@@@entity_uri@@@> ;
            geom:geometry [ ogc:asWKT ?ag ] .
        FILTER(bif:st_intersects(?sg, ?ag, 10))
    } LIMIT 10


***


**Template id**: 5

**Dataset**: Europeana

**Description:** Retrieve 5 18th century Europeana objects from a place (country).
##### SPARQL endpoint http://europeana.ontotext.com/sparql

    PREFIX edm: <http://www.europeana.eu/schemas/edm/>
    PREFIX ore: <http://www.openarchives.org/ore/terms/>
    CONSTRUCT {
        ?CHO edm:HasMet <@@@entity_uri@@@>
    } WHERE {
        ?EuropeanaObject  edm:year  ?year ;
        edm:hasMet <@@@entity_uri@@@> . 
        ?EuropeanaObject ore:proxyFor ?CHO .
        FILTER (?year < "1800") 
        FILTER (?year > "1700")
    } LIMIT 5

Example data for enrichment can be downloaded from [here](https://github.com/freme-project/e-Link/blob/master/src/main/resources/data/test-for-template-5.ttl).

Test query:

    curl -v -X POST -d @test-for-template-5.ttl "http://api-dev.freme-project.eu/current/e-link/documents/?outformat=turtle&templateid=5" -H "Content-Type: text/turtle"

Note: there is issue with the SPARQL endpoint.


***


**Template id**: 6

**Dataset**: DBpedia live

**Description:** enriches named entities in the input document with a list of events close to that entity. This is a template with a user defined parameter `event_type`, so when calling the endpoint the `event_type` parameter should be specified.

    curl -v -X POST -d @test-for-template-6.ttl "http://localhost:8080/e-link/documents/?outformat=turtle&templateid=6&event_type=SocietalEvent" -H "Content-Type: text/turtle"

##### SPARQL endpoint http://live.dbpedia.org/sparql

    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
    CONSTRUCT {
        ?event <http://dbpedia.org/ontology/place> <http://dbpedia.org/resource/Berlin> .
    }
    WHERE {
        ?event rdf:type <http://dbpedia.org/ontology/@@@event_type@@@> .
        ?event <http://dbpedia.org/ontology/place> ?o .
    } LIMIT 10

Example data for enrichment can be downloaded from [here](https://github.com/freme-project/e-Link/blob/master/src/main/resources/data/test-for-template-6.ttl).

Test query:

    curl -v -X POST -d @test-for-template-6.ttl "http://api-dev.freme-project.eu/current/e-link/documents/?outformat=turtle&templateid=6&event_type=SocietalEvent" -H "Content-Type: text/turtle"


***


**Template id**: 7

**Dataset**: Linked Geo Data

**Description:** enriches a named entity of type place with a list of 10 bakaries in radius of 10km from the place.

    curl -v -X POST -d @test-for-template-7.ttl "http://localhost:8080/e-link/documents/?outformat=turtle&templateid=7" -H "Content-Type: text/turtle"

##### SPARQL endpoint http://linkedgeodata.org/vsnorql/

    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX ogc: <http://www.opengis.net/ont/geosparql#>
    PREFIX geom: <http://geovocab.org/geometry#>
    PREFIX lgdo: <http://linkedgeodata.org/ontology/>
    PREFIX bif: <http://www.openlinksw.com/schemas/bif#>
    
    CONSTRUCT {
        ?s <http://xmlns.com/foaf/0.1/based_near> <@@@entity_uri@@@> .
    } WHERE {
        ?s
            a lgdo:Bakery ;
            geom:geometry [ ogc:asWKT ?sg ] .
        ?a
            owl:sameAs <@@@entity_uri@@@> ;
            geom:geometry [ ogc:asWKT ?ag ] .
        FILTER(bif:st_intersects(?sg, ?ag, 10))
    } LIMIT 10

Example data for enrichment can be downloaded from [here](https://github.com/freme-project/e-Link/blob/master/src/main/resources/data/test-for-template-7.ttl).

Test query:

    curl -v -X POST -d @test-for-template-7.ttl "http://api-dev.freme-project.eu/current/e-link/documents/?outformat=turtle&templateid=7" -H "Content-Type: text/turtle"

Note: there is an issue with the SPARQL endpoint.


***


# e-Publishing

## Creating an EPUB file based on HTML, CSS, JS, pictures, audio and video files.

#### Parameters

Following set of parameters are supported:

- 'htmlZip': the zip file containing the html-files (and additional files)
- 'metadata': the metadata (JSON) to build the EPUB.
 - epubVersion: the EPUB version (as String) to be used ("2" for EPUB2; other String or not providing this parameter results in EPUB3)
 - titles: a list of Strings where each String represents one title
 - authors: a list of Strings where each String represents one author
 - illustrators: a list of Strings where each String represents one illustrator
 - creators: a list of Strings where each String represents one creator
 - subjects: a list of Strings where each String represents one subject
 - coverImage: the location of the cover image inside the zip file
 - language: the language of the content (e.g., 'en')
 - source: the original source of the content
 - description: the description of the EPUB
 - rights: the rights applicable to the EPUB
 - identifier: the identifier is represented by 'value', 'scheme' is optional and represents the used scheme corresponding with the value.
 - tableOfContents: it is an ordered list of the chapters/sections in the EPUB. For each you provide the title and the corresponding HTML file (= resource). If no tableOfContents is provided, the service will do a best effort at creating one. However, when no (x)html file is found in the root of the zip, the service will return an invalid EPUB.

More information about the different parameters of the `metadata` parameter can be found [here](http://www.idpf.org/epub/30/spec/epub30-publications.html#sec-package-def).

#### Examples

##### Metadata JSON
```
{
  "titles":["Alice in Utopia","Alice in Europe"],
  "authors":["Joske Vermeulen", "Nick Borth"],
  "illustrators":["Frans Vervaacke", "John Riplosh"],
  "creators":["Joske Vermeulen", "Nick Borth"],
  "subjects":["alice", "rabbit"],
  "coverImage":"cover.jpeg",
  "language":"en",
  "source":"",
  "description":"This is the story about Alice in wonderland, involving a rabbit etc.",
  "rights":"",
  "identifier":{
    "scheme":"",
    "value":"urn:1235-568-2235"
  },
  "tableOfContents":[
    {
      "title":"Chapter 1",
      "resource":"01.xhtml"
    },
    {
      "title":"Chapter 2",
      "resource":"02.xhtml"
    }
  ]
}
```

##### Call the service via command line
`curl --form "htmlZip=@alice.zip" --form metadata='json-string' http://api-dev.freme-project.eu/current/e-publishing/html > result.epub`

##### Test Zip-files
All can be found [here](https://drive.google.com/drive/folders/0B_Fh3PcCczdRb3pQaEhNODRRcU0/0B8CeKhHCOSqUfi1SdkMwYzE0YlJWT053c00wV1J3RDhldjExYWh1Y2VhSENjaXdrWW5oa28/0B8CeKhHCOSqUflV2Y2V1YjBHWnYyekRJTm5qdkI4N2dyZHdFa2pGR0R0RFRoa2ZEZ0U3N0k/0B8CeKhHCOSqUfk5oSDZMMDNBNmMta1B0V0t0SDI2dzg2aG9DTllGdkxNRDNRWGF4TlpEclE?ltmpl=drive).
- [Alice in Wonderland](https://drive.google.com/open?id=0B-qMtkPK-unYbVROT1J2TTRycDg&authuser=0) (basic xhtml)
- [A Shared Culture](https://drive.google.com/open?id=0B-qMtkPK-unYdWlHTWMyS2VaV28&authuser=0) (xhtml + audio + video)


***


# Tilde e-Terminology

Annotate text with terminology information using Tilde Terminology service.

Endpoint http://api-dev.freme-project.eu/current/e-terminology/tilde.
Parameters can be submitted via URL or via post body. A list of available language pairs is [here](https://term.tilde.com/resources).
* source-lang: source language, e.g. "de","en". Language if text submitted
* target-lang: target language, e.g. "de", "en". Language for targeted terms
* domain: optional. If given - it filters out by domain proposed terms. Available domains here:
https://term.tilde.com/domains (should pass just ID, eg, TaaS-1001, that means Agriculture)

Example call for local broker: POST http://api-dev.freme-project.eu/current/e-terminology/tilde?input=hello+world&informat=text&source-lang=en&target-lang=de

Example with domains specified:
http://api-dev.freme-project.eu/current/e-terminology/tilde?input=hello+world&informat=text&source-lang=en&target-lang=de&domain=TaaS-1000