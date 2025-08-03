
<?xml version="1.0" encoding="UTF-8"?>
<rdf:RDF 
    xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    xmlns:skos="http://www.w3.org/2004/02/skos/core#"
    xmlns:dcterms="http://purl.org/dc/terms/"
    xmlns:myos="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/MyOntology">

    <skos:ConceptScheme rdf:about="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/MyOntology">
        <dcterms:title>MyOS Ontology</dcterms:title>
        <skos:definition>The foundational ontology for the MyOS project, defining core concepts and their relationships.</skos:definition>
        <skos:hasTopConcept rdf:resource="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/Symbiorithm"/>
        <skos:hasTopConcept rdf:resource="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/Relationships"/>
    </skos:ConceptScheme>

    <skos:Concept rdf:about="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/Symbiorithm-Concept">
        <skos:prefLabel xml:lang="en">Symbiorithm</skos:prefLabel>
        <skos:definition>A dually recursive process where two parts are required to make one whole.</skos:definition>
        <skos:related rdf:resource="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/Relationships-Concept"/>
        <skos:inScheme rdf:resource="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/MyOS_Ontology"/>
    </skos:Concept>

    <skos:Concept rdf:about="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/Relationships-Concept">
        <skos:prefLabel xml:lang="en">Relationships</skos:prefLabel>
        <skos:definition>The links and connections between concepts, processes, and entities within the MyOntology.</skos:definition>
        <skos:related rdf:resource="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/Symbiorithm-Concept"/>
        <skos:inScheme rdf:resource="https://github.com/zakdegarmo/MyOS-Core-Logic/wiki/MyOS_Ontology"/>
    </skos:Concept>

</rdf:RDF>