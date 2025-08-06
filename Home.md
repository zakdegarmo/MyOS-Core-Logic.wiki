<?xml version="1.0" encoding="UTF-8"?>
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:skos="http://www.w3.org/2004/02/skos/core#"
         xmlns:dcterms="http://purl.org/dc/terms/"
         xmlns:myos="http://github.com/zakdegarmo/MyOS-Core-Logic/wiki/Home/"
         xmlns:myos-dir="urn:myos:directory:">

  <skos:ConceptScheme rdf:about="myos:MyOS-Project-Root">
    <skos:prefLabel>MyOS Project Root</skos:prefLabel>
    <skos:definition>The foundational index for the entire MyOS project.</skos:definition>
    <skos:hasTopConcept rdf:resource="urn:myos:directory:project-index"/>
  </skos:ConceptScheme>

  <skos:Concept rdf:about="urn:myos:directory:project-index">
    <skos:prefLabel>MyOS Project Index</skos:prefLabel>
    <skos:definition>A semantic index of directories and files.</skos:definition>
    <skos:hasTopConcept>
      <skos:Concept rdf:about="urn:myos:directory:C:\Users\zakde\Documents\MyScripts">
        <skos:prefLabel>MyScripts Directory</skos:prefLabel>
        <skos:notation>
          <rdf:Description>
            <rdf:type rdf:resource="http://www.w3.org/1999/02/22-rdf-syntax-ns#Bag"/>
            <skos:notationElement>⚹</skos:notationElement>
            <skos:notationElement>☿</skos:notationElement>
            <skos:notationElement>🜔</skos:notationElement>
            <skos:notationElement>🝧</skos:notationElement>
            <skos:notationElement>🜄</skos:notationElement>
            <skos:notationElement>🝫</skos:notationElement>
            <skos:notationElement>☉</skos:notationElement>
            <skos:notationElement>♀</skos:notationElement>
            <skos:notationElement>🜍</skos:notationElement>
            <skos:notationElement>🜋</skos:notationElement>
          </rdf:Description>
        </skos:notation>
        <skos:narrower>
          <skos:Concept rdf:about="urn:myos:directory:C:\Users\zakde\Documents\MyScripts\py">
            <skos:prefLabel>Python Scripts Directory</skos:prefLabel>
          </skos:Concept>
        </skos:narrower>
      </skos:Concept>
    </skos:hasTopConcept>
  </skos:Concept>

</rdf:RDF>

Welcome to the MyOS-Core-Logic wiki!
index of additions:

{8.3.25:[{created the pages MyOntology, and Symbiorithm, Competency-Questions-for-MyOntology}, {added XML header for MyOntology page}]}