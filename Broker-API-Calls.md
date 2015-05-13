# General

The Broker listens on port 8080. All API calls support the parameter "inputType". Valid values are
* plaintext
* text/turtle
* application/json+ld

All API calls support the header "Accept" that controls the NIF output format. Default value is application/json+ld. Valid values are
* text/turtle
* application/json+ld

# Tilde e-Translation

The API will be changed as soon as Tilde releases the new version of TildeMT.

Tilde e-Translate has endpoint http://rv1460.1blu.de:8080/e-translation/tilde . It supports only HTTP POST requests.
Parameters can be submitted via URL or via form-data post body:
* input: plaintext or NIF
* inputType: see above
* client-id: temporary until tilde has finished the new api
* translation-system-id: temporary until tilde has finished the new api
* source-lang: source language, e.g. "de" or "en". This control right now only the annotation in NIF. The source language for translation is currently controlled by translation-system-id
* target-lang: target language, e.g. "de" or "en". This control right now only the annotation in NIF. The target language for translation is currently controlled by translation-system-id
* domain: unused optional dummy parameter

Example call for local broker: POST http://rv1460.1blu.de:8080/e-translate/tilde?input=hello+world&input-type=plaintext&client-id=u-bd13faca-b816-4085-95d5-05373d695ab7&source-lang=de&target-lang=en&translation-system-id=smt-76cd2e73-05c6-4d51-b02f-4fc9c4d40813

# e-Entity
The service has base URI `http://rv1460.1blu.de:8080/e-entity/{engine-name}` and it can currently process only English texts. It supports GET and POST requests.

#### Parameters

Following set of parameters are supported:

* `input`: plain text sent as value of the `input` parameter (part of the URL)
* `language`: unused optional dummy parameter

The service also accepts text sent as NIF document. The text of the `nif:isString` property (attached to the `nif:Context` document) will be used for processing.

The API currently supports the DBpedia Spotlight implementation (`dbpedia-spotlight`). The specific parameters of the DBpedia Spotlight are as follows:

* `confidence`: e-entity implementation specific parameter.

#### Examples:

    curl -v "http://rv1460.1blu.de:8080/e-entity/dbpedia-spotlight?confidence=0.3&input=This+is+Germany." -H "Accept: text/turtle"

    curl -v "http://rv1460.1blu.de:8080/e-entity/dbpedia-spotlight?confidence=0.3&input=This+is+Germany." -H "Accept: application/json-ld"

    curl -X POST -d @../src/main/resources/data/data.ttl "http://rv1460.1blu.de:8080/e-entity/dbpedia-spotlight/?confidence=0.3" -H "Content-Type: text/turtle" -H "Accept: text/turtle"

# e-Link

The service has base URI `http://rv1460.1blu.de:8080/e-link/{engine-name}`. It receives NIF document (with annotated entities) and performs enrichment with pre-defined templates.

Following set of parameters are supported:

* `templateid`: the ID of the template to be used for enrichment
* `informat`: specifies in what format the data sent for enrichment is
* `outformat`: specifies in what format the enriched data should be returned

`Accept` and `Content-Type` headers are also considered and implemented. Note that the `informat` and `outformat` parameters have higher priority then the `Accept` and `Content-Type` headers.

#### Examples:

`curl -X POST -d @data.ttl "http://rv1460.1blu.de:8080/e-link/?outformat=turtle&templateid=1" -H "Content-Type: text/turtle" `