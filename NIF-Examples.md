This pages provide several examples of using NIF and its role in FREME e-services.

## Contents:

1. [Describing documents with NIF](https://github.com/freme-project/technical-discussion/wiki/NIF-Examples/#user-content-describing-documents-with-nif)
2. [Describing Strings with NIF](https://github.com/freme-project/technical-discussion/wiki/NIF-Examples/#describing-strings-with-nif)
3. [Keeping provenance in NIF](https://github.com/freme-project/technical-discussion/wiki/NIF-Examples/#Keeping-provenance-in-NIF)
4. [Linking Strings with LOD Resources and Ontological Classes](https://github.com/freme-project/technical-discussion/wiki/NIF-Examples/#Linking-Strings-with-LOD-Resources-and-Ontological-Classes)
5. [e-Entity and NIF](https://github.com/freme-project/technical-discussion/wiki/NIF-Examples/#e-entity-and-nif)
5. [e-Translation and NIF](https://github.com/freme-project/technical-discussion/wiki/NIF-Examples/#e-translation-and-nif)
5. [e-Publishing and NIF](https://github.com/freme-project/technical-discussion/wiki/NIF-Examples/#e-publishing-and-nif)
5. [e-Terminology and NIF](https://github.com/freme-project/technical-discussion/wiki/NIF-Examples/#e-terminology-and-nif)
5. [e-Link and NIF](https://github.com/freme-project/technical-discussion/wiki/NIF-Examples/#e-link-and-nif)

# Describing documents with NIF

* `nif:Context`: represents the document containing text
* `nif:isString`: the actual content of the document
    
***

    @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .

    <http://example.org/document/1#char=0,11>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "the content"^^xsd:string;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "11"^^xsd:nonNegativeInteger;
        nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html> .

# Describing Strings with NIF

* `nif:String` - used to annotate strings in a document
* `nif:anchorOf` - contains the string content

***

    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .

    <http://example.org/document/1#char=0,21>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "We talk about Xiamen."^^xsd:string;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "21"^^xsd:nonNegativeInteger;
        nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html> .

    <http://example.org/document/1#char=14,20>
        a nif:String , nif:RFC5147String , nif:Word, nif:Phrase;
        nif:referenceContext <http://example.org/document/1#char=0,21> ;
        nif:anchorOf "Xiamen"^^xsd:string ;
        nif:beginIndex "14"^^xsd:nonNegativeInteger ;
        nif:endIndex "20"^^xsd:nonNegativeInteger ;
        nif:wasConvertedFrom <http://example.org?t=url&f=html&i=http://somewebpage.com#char=0,2820> ;
        itsrdf:taIdentRef  <http://dbpedia.org/resource/Xiamen> .
        itsrdf:taClassRef  <http://dbpedia.org/ontology/City> ;
        itsrdf:taClassRef  <http://dbpedia.org/ontology/Settlement> ;
        itsrdf:taClassRef  <http://dbpedia.org/ontology/PopulatedPlace> ;
        itsrdf:taClassRef  <http://dbpedia.org/ontology/Place> ;

# Keeping provenance in NIF

* `nif:sourceURL` - used to link the `nif:Context` to the document URL
* `nif:wasConvertedFrom` - more precise and pinpoints exact locations where a certain NIF String `wasConvertedFrom`

***

    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
    
    <http://example.org/document/1#char=0,21>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "We talk about Xiamen."^^xsd:string;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "21"^^xsd:nonNegativeInteger;
        nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html> .
    
    <http://example.org/document/1#char=14,20>
        a nif:String , nif:RFC5147String , nif:Word, nif:Phrase ;
        nif:referenceContext <http://example.org/document/1#char=0,21> ;
        nif:anchorOf "Xiamen"^^xsd:string ;
        nif:beginIndex "14"^^xsd:nonNegativeInteger ;
        nif:endIndex "20"^^xsd:nonNegativeInteger ;
        nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html> .
        nif:wasConvertedFrom <http://example.com/?informat=html&intype=url&input=http://differentday.blogspot.com/2007_01_01_archive.html/&xpath=/html/body[1]/h2[1]/span[1]/text()[1]>.
	
# Linking Strings with LOD Resources and Ontological Classes

Reusing ITS 2.0 RDF Ontology (link)
* `itsrdf:taIdentRef` - holds an IRI, which represents the String
* `itsrdf:taClassRef` - holds an IRI, which describes the String class

***

    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
    @prefix itsrdf: <http://www.w3.org/2005/11/its/rdf#> .
    
    <http://example.org/document/1#char=0,21>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "We talk about Xiamen."^^xsd:string;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "21"^^xsd:nonNegativeInteger;
        nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html> .
    
    <http://example.org/document/1#char=14,20>
        a nif:String , nif:RFC5147String , nif:Word, nif:Phrase ;
        nif:referenceContext <http://example.org/document/1#char=0,21> ;
        nif:anchorOf "Xiamen"^^xsd:string ;
        nif:beginIndex "14"^^xsd:nonNegativeInteger ;
        nif:endIndex "20"^^xsd:nonNegativeInteger ;
        itsrdf:taIdentRef  <http://dbpedia.org/resource/Xiamen> .
        itsrdf:taClassRef  <http://dbpedia.org/ontology/City> ;
        itsrdf:taClassRef  <http://dbpedia.org/ontology/PopulatedPlace> ;
        itsrdf:taClassRef  <http://dbpedia.org/ontology/Place> ;


# e-Entity and NIF

* results from e-entity services (NER) in NIF
* input is a plain text (or NIF), output in NIF

***

    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
    @prefix itsrdf: <http://www.w3.org/2005/11/its/rdf#> .
    
    // NIF document for processing - named entity extraction.
    <http://example.org/document/1#char=0,21>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "We talk about Xiamen."^^xsd:string;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "21"^^xsd:nonNegativeInteger;
        nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html> .
    
    // Detected entity mention linked with its DBpedia representation and ontology class.
    <http://example.org/document/1#char=14,20>
        a nif:String , nif:RFC5147String , nif:Word, nif:Phrase ;
        nif:referenceContext <http://example.org/document/1#char=0,21> ;
        nif:anchorOf "Xiamen"""^^xsd:string ;
        nif:beginIndex "14"^^xsd:nonNegativeInteger ;
        nif:endIndex "20"^^xsd:nonNegativeInteger ;
        itsrdf:taIdentRef  <http://dbpedia.org/resource/Xiamen> .
        itsrdf:taClassRef  <http://dbpedia.org/ontology/City> ;

# e-Translation and NIF

## Example 1.

* input content to be enriched - plain text or NIF
* translated content in target language represented as NIF
* modelled as NIF with “help” of ITS 2.0

***
    @prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .
    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
    @prefix itsrdf: <http://www.w3.org/2005/11/its/rdf#> .
    
    // Input NIF document for translation.
    <http://example.org/document/1#char=0,17>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "text to translate"@en;
        itsrdf:translate "yes" ;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "17"^^xsd:nonNegativeInteger;
        nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html> .
    
    // Translated document in NIF.
    <http://example.org/document/1#char=0,17>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "text to translate"@en;
        itsrdf:target "translated text"@fr ;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "17"^^xsd:nonNegativeInteger;
        nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html> .
***

## Example 2.

* itsrdf:translate - selector for content intended for translation
* can be attached individually to each NIF string


***

    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
    @prefix itsrdf: <http://www.w3.org/2005/11/its/rdf#> .
    
    // Input NIF document for translation.
    <http://example.org/document/1#char=0,17>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "text to translate"@en;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "3680"^^xsd:nonNegativeInteger.
    
    // String within the document intended for translation.
    <http://example.org/document/1#char=0,4>
        a nif:String , nif:RFC5147String ;
        nif:anchorOf "text"@en;
        itsrdf:translate "yes" ;
        nif:referenceContext <http://example.org/document/1#char=0,17>.
    
    // String within the document not intended for translation.
    <http://example.org/document/1#char=8,17>
        a nif:String , nif:RFC5147String ;
        nif:anchorOf "translate"@en;
        itsrdf:translate "no" ;
        nif:referenceContext <http://example.org/document/1#char=0,17>.


***


* the idea: model the translated content as separated NIF document (link)


***

    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
    @prefix itsrdf: <http://www.w3.org/2005/11/its/rdf#> .
    @prefix vt: <http://www.w3.org/2005/11/its/rdf#> .
    
    // Input NIF document for translation.
    <http://example.org/document/en#char=0,55>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "My destination is only a 'hop-and-a-skip' from my home."@en;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "55"^^xsd:nonNegativeInteger;
        itsrdf:translate "yes" .
    
    // NIF document containing the translated content.
    <http://example.org/document/de#char=0,57>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:anchorOf "Mein Ziel ist nur ein 'Katzen-sprung' von meinem Zuhause."@de;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "57"^^xsd:nonNegativeInteger;
    
    // Link between the translated document and the source.
    <http://example.org/document/en#char=0,55>
        vt:translatedAs <http://example.org/document/de#char=0,57>.


# e-Terminology and NIF

* input content to be processed - plain text or NIF
* content with annotated terms in NIF


***


    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
    @prefix itsrdf: <http://www.w3.org/2005/11/its/rdf#> .
    
    // Input NIF document to be processed.
    <http://example.org/document/1#char=0,131>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "A computer is a general purpose device that can be programmed to carry out a set of arithmetic or logical operations automatically."@en;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "131"^^xsd:nonNegativeInteger.
    
    // Annotated terminology in NIF.
    <http://example.org/document/1#char=2,10>
        a nif:String , nif:RFC5147String ;
        nif:anchorOf "computer"@en;
        itsrdf:termInfoRef <http://term.tilde.com/terms/collectionX#1431254> ;
        itsrdf:term "yes" ;
        nif:referenceContext <http://example.org/document/1#char=0,131>.


# e-Publishing and NIF

* NIF to represent enriched content with schema.org metadata
* visualize results in HTML; NIF -> HTML+microdata


***

    @prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
    @prefix itsrdf: <http://www.w3.org/2005/11/its/rdf#> .

    // The NIF document.
    <http://example.org/document/1#char=0,59>
        a nif:String , nif:Context , nif:RFC5147String ;
        nif:isString "Gringoire, a practical philosopher of the streets of Paris."@en;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "59"^^xsd:nonNegativeInteger.
    
    // Annotated entity mention with link to DBpedia resource.
    <http://example.org/document/1#char=0,9>
        a nif:String , nif:RFC5147String ;
        nif:anchorOf "Gringoire"@en;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "9"^^xsd:nonNegativeInteger.
        itsrdf:taIdentRef <http://dbpedia.org/resource/Pierre_Gringoire> ;
        nif:referenceContext <http://example.org/document/1#char=0,59>.
    
    // Visualised NIF: HTML + microdata.
    <p><span about="http://dbpedia.org/resource/Pierre_Gringoire" property="schema:name">Gringoire</span>, a practical philosopher of the streets of Paris.</p>


# e-Link and NIF

* Enriching content with additional information.


***

    // Input: Annotated entity mention with link to a DBpedia resource.
    <http://example.org/document/1#char=0,6>
        a nif:String , nif:RFC5147String ;
        nif:anchorOf "Berlin"@en;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "6"^^xsd:nonNegativeInteger;
        itsrdf:taIdentRef <http://dbpedia.org/resource/Berlin> .

    // Output Entity enriched with geo-coordinates.
    <http://example.org/document/1#char=0,6>
        a nif:String , nif:RFC5147String ;
        nif:anchorOf "Berlin"@en;
        nif:beginIndex "0"^^xsd:nonNegativeInteger;
        nif:endIndex "6"^^xsd:nonNegativeInteger;
        itsrdf:taIdentRef <http://dbpedia.org/resource/Berlin>;
        geo:lat "52.516666";
        geo:long "13.383333" .	

