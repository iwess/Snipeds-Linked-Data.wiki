# Linked Data Link Introduction Collection: Learned - Resources - Things to know

## STATS LOD Datasets
* [http://stats.lod2.eu/](http://stats.lod2.eu/)   
* [http://lod-cloud.net/](http://lod-cloud.net/)

![LOD Cloud](http://lod-cloud.net/)

* State of the LOD Cloud 2014
[http://linkeddatacatalog.dws.informatik.uni-mannheim.de/state/](http://linkeddatacatalog.dws.informatik.uni-mannheim.de/state/)

___
  

## Querrying with SPARQL   

* via SPARQL Endpoint
     * dbpedia : http://dbpedia.org/sparql   
     *   

* [https://www.w3.org/TR/rdf-sparql-query/](https://www.w3.org/TR/rdf-sparql-query/)
 
    * FILTER REGEX -> [https://regexone.com/](https://regexone.com/)
    * SERVICE -> querry over several SPARQL Endpoint, RDF Datasets
    * OPTION
    * BOUND
    * GRAPH -> if named -> explicit adressable - FROM NAMED GRAPH   

         ask SPARQL Endpoint which is available:   

        SELECT DISTINCT ?g   
    WHERE {   
   GRAPH ?g { ?s ?p ?o . }   
          }   

    * ASK
    * DISCRIBE
    * CONSTRUCT



### * SPARQL Querry Editor - Snipeds: 

Querry - [Count Scientists in dbpedia - list birthplace by countries eng](http://dbpedia.org/sparql?default-graph-uri=http%3A%2F%2Fdbpedia.org&qtxt=SELECT+DISTINCT+xsd%3Astring%28%3Fcountry_name%29+COUNT%28%3Fauthor%29+as+%3Fcount++WHERE+%7B%0D%0A%3Fauthor+rdf%3Atype+dbo%3AWriter+%3B%0D%0A+++++++++++dbo%3AbirthPlace+%3Fbirthplace+.%0D%0A%3Fbirthplace+dbo%3Acountry+%3Fcountry+.%0D%0A%3Fcountry+rdfs%3Alabel+%3Fcountry_name+FILTER+%28lang%28%3Fcountry_name%29%3D%22en%22%29+.%0D%0A%7D+GROUP+BY+%3Fcountry_name%0D%0AORDER+BY+DESC%28%3Fcount%29%0D%0A&format=text%2Fhtml&CXML_redir_for_subjs=121&CXML_redir_for_hrefs=&timeout=30000&debug=on )
______
## LOD Programming

* [flib.github.io/sparqlwrapper/](flib.github.io/sparqlwrapper/) - SPARQL Wrapper Python   

* [http://www.dotnetrdf.org/](http://www.dotnetrdf.org/) - DOTNET RDF C# - Open Source .NET Library for RDF   

* [https://github.com/semsol/arc2/wiki](https://github.com/semsol/arc2/wiki) - Easy RDF and SPARQL for LAMP systems (PHP)   

*
*

___

## Data-Viz   

* Google Geo Chart 
* change csv format via sed, awk
* RStudio
* ...
___
 
# To Know


## RDF

* RDF Schema 1.1: [https://www.w3.org/TR/rdf-schema/#ch_seq](https://www.w3.org/TR/rdf-schema/#ch_seq)
* RDF 1.1 Concepts and Abstract Syntax: [https://www.w3.org/TR/2013/WD-rdf11-concepts-20130115/#xsd-datatypes](https://www.w3.org/TR/2013/WD-rdf11-concepts-20130115/#xsd-datatypes)

___

* [http://schema.org/Place](http://schema.org/Place)

* [http://wiki.dbpedia.org/](http://wiki.dbpedia.org/)
* Ontology: [http://dbpedia.org/ontology/Person](http://dbpedia.org/ontology/Person)

* Linked Open Vocabularies: [http://lov.okfn.org/dataset/lov/](http://lov.okfn.org/dataset/lov/)  

  foaf : [http://www.foaf-project.org/](http://www.foaf-project.org/)

__

## OWL
* OWL - semantic fragment of First Order Logic (FOL)
* based on SROIQ(D)
* OWL namespace: @prefix owl: <http://www.w3.org/2002/07/owl#>



___
## Tools:
[https://search.google.com/structured-data/testing-tool](https://search.google.com/structured-data/testing-tool)

___
## Create your own Ontologies

* [http://www.w3.org/wiki/Ontology_editors](http://www.w3.org/wiki/Ontology_editors)
* [http://protege.stanford.edu/](http://protege.stanford.edu/)
* [http://protege.stanford.edu/publications/ontology_development/ontology101.pdf](http://protege.stanford.edu/publications/ontology_development/ontology101.pdf)    

Data Publication:   
* Best Practices for Publishing Linked Data : https://www.w3.org/TR/ld-bp/
* Tripple Stores
   * Fuseki: [http://jena.apache.org/documentation/fuseki2/index.html](http://jena.apache.org/documentation/fuseki2/index.html)
   * [https://virtuoso.openlinksw.com/](https://virtuoso.openlinksw.com/)
* [http://d2rq.org/](http://d2rq.org/)   

Interfaces / Linked Data Frontend for SPARQL Endpoints  
* [http://wifo5-03.informatik.uni-mannheim.de/pubby/](http://wifo5-03.informatik.uni-mannheim.de/pubby/)



___   

## More:
* [http://linkeddatabook.com/editions/1.0/](http://linkeddatabook.com/editions/1.0/)
* Cookbook for Open Government Linked Data: [https://www.w3.org/2011/gld/wiki/Linked_Data_Cookbook](https://www.w3.org/2011/gld/wiki/Linked_Data_Cookbook)

