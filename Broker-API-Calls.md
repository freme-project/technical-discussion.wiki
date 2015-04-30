# General

* The Broker listens on port 8080
* All API calls support the parameter "inputType". Valid values are
    * plaintext
    * text/turtle
    * application/json+ld
* All API calls support the header "Accept" that controls the NIF output format. Default value is application/json+ld. Valid values are
    * text/turtle
    * application/json+ld