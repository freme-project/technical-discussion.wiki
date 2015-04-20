This pages provide several examples of using NIF and its role in FREME e-services.

# Describing documents and annotations

`@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .`
`@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .`
`@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .`
`@prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .`

`<http://example.org/document/1#char=0,11>`
	`a nif:String , nif:Context , nif:RFC5147String ;`
	`nif:isString "the content"^^xsd:string;`
	`nif:beginIndex "0"^^xsd:nonNegativeInteger;`
	`nif:endIndex "11"^^xsd:nonNegativeInteger;`
	`nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html> .`


