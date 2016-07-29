To achieve semantic interoperability the creation of a ontology service is a prerequisite. Functionally, the ontology service of the Big Machine makes an ontologically well defined set of metadata available to data providers and data users. The ontology provides an unambiguous way to define the meaning of concepts captured in the data. Also it defines the meaning of relationships between concepts and the context in they should be viewed, if these are available. 

An ontology can thus be seen as a semantically more precise version of an enterprise (meta)datamodel, a data dictionary or a terminology (see picture below, [source](http://www.mkbergman.com/374/an-intrepid-guide-to-ontologies/)).

![Semantic Spectrum](https://cloud.githubusercontent.com/assets/2337314/17255349/da69a926-5586-11e6-8d52-693e494e1b86.png)

# On which ontology will the Big Machine be based?
First of all there is not one good ontology. Ontologies have a certain domain and so, depending on the question, a certain set of ontologies is suitable to use. There are many biomedical ontologies (500+) and the best place to start search for "good" ones, is the [Bioportal(http://bioportal.bioontology.org/). Besides the domain coverage, a crucial consideration are whether or not the ontologies are well constructed and internally consistent, well maintained, broadly used, not too unwieldy and open-access.

| Name | Domain | Classes | Properties | Format | Popularity (DLs) | License |
| --- |--- | ---: | ---: | --- | ---: | --- |
| [UO](http://bioportal.bioontology.org/ontologies/UO) | Units of measurement | 331 | 0 | RDF | | Open |
| [LOINC](http://bioportal.bioontology.org/ontologies/LOINC) | Laboratory Observations | 175k | 120 | RDF | 1000-4000 | Open |
| [SNOMED](http://bioportal.bioontology.org/ontologies/SNOMEDCT) | Medicine | 320k | 150 | Non-formal | 5000-25000 | Closed |

# Combining and extending the base ontologies
Selecting a set of base ontologies which underlie the Big Machine ontology service is not sufficient. In many cases, and especially in research, new concepts are defined "on-the-fly" which have not yet been defined in an ontology or of which the definition is not clear, so the Big Machine Ontology service needs to be extensible. Also current ontologies are usually quite well developed in the hierarchy and terminology of concepts (classes) but much less developed in defining the relationships between concepts (properties). Finally, the domains of ontologies may overlap and equivalent classes and properties between ontologies need to be declared for the ontology service to be able to link ontologies.

