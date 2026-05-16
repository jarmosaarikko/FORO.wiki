Welcome!

Originally a project gathering information about Forestry information management throught taxonomies, vocabularies and ontologies but may now include also other data models. 

**Situation:** Separate Forestry library classifications (e.g. GFDC) are becoming obsolete after about 100 years of existance as forestry special libraries are disappering or amalgated to larger Natural Resources Libraries. 

**Objective:** We should progress towards the age of AI by transforming the knowledge kneaded in the classifications.  The first task seems to be to identify the concepts in the categories and build a new ontological hierarchy out of them.  In a good case the basic structure would be similar to other existing and related ontologies so that mappings and relationships between them could be created.  

After you create the **ontology**, you need add data with instances of the ontology classes to create a **knowledge graph**.  

While analyzing the original data of classifications and vocabularies it will be important to identify the distinctive "classes" and "individuals" within them.  To enrich the graph, you will need to add additional relationship properties between the classes and between the individuals (eg. host--parasite, predator-prey, herbivore--plant,  soil--forest type, forest type--indicator species, species--geopgraphical area, etc.) 

### Data sources

' One possible option is to use the FAO [AGROVOC](https://agrovoc.fao.org/) ontology and its "[agrontology](https://www.fao.org/agrovoc/agrontology)" properties of relationships as a model. AGROVOC is already [linked](https://www.fao.org/agrovoc/linked-data) to a dozen or more other ontologies.
   - http://aims.fao.org/aos/agrovoc/void.ttl# - the concepts
   - http://aims.fao.org/aos/agrontology# . the relationships

- Another source for terms is the SILVATERM database created at IUFRO. This service has been terminated at the IUFRO website but the project has the data in three formats (.mdb, sqlite and csv).  For preview we have used  https://inloop.github.io/sqlite-viewer/#  to have a quick look. We do not know yet, if the dataset is complete and workable or not.

- GFDC classification has a list of terms also which are mapped to the classes which will be one source data set. -    - https://github.com/jarmosaarikko/GFDC
- We are still looking for other options such as Gemet by EEA. -   - https://www.eionet.europa.eu/gemet/en/about/
