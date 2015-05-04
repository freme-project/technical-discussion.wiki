# General

The Broker listens on port 8080. All API calls support the parameter "inputType". Valid values are
* plaintext
* text/turtle
* application/json+ld

All API calls support the header "Accept" that controls the NIF output format. Default value is application/json+ld. Valid values are
* text/turtle
* application/json+ld

# Tilde e-Translation

The API will be updated as soon as Tilde releases the new version of TildeMT.

Tilde e-Translate has endpoint http://example.com/e-translate/tilde . It supports only HTTP POST requests.
Parameters can be submitted via URL or via form-data post body:
* input: plaintext or NIF
* inputType: see above
* client-id: temporary until tilde has finished the new api
* translation-system-id: temporary until tilde has finished the new api
* source-lang: source language, e.g. "de" or "en"
* target-lang: target language, e.g. "de" or "en"
* domain: unused optional dummy parameter

Example call for local broker: [http://localhost:8080/e-translate/tilde?input=hello world&input-type=plaintext&client-id=u-bd13faca-b816-4085-95d5-05373d695ab7&source-lang=de&target-lang=en&translation-system-id=smt-76cd2e73-05c6-4d51-b02f-4fc9c4d40813](http://localhost:8080/e-translate/tilde?input=hello world&input-type=plaintext&client-id=u-bd13faca-b816-4085-95d5-05373d695ab7&source-lang=de&target-lang=en&translation-system-id=smt-76cd2e73-05c6-4d51-b02f-4fc9c4d40813)