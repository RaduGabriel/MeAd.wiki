
http://mead.bevo.ro/
https://www.youtube.com/watch?v=31so-Zm1BNo&feature=youtu.be

#APIs Used
##GeoNames Api
We used GeoNames Api to extract data about all the countries , like population,  density , aria surface and country code.  
CoDQL Api
CodQL(Cause of Death Query online) was used to extract statistics about cause of deaths in different countries around the world.  Every cause of death was recorded in the database with following information: country, deaths, year and the ICD-10 code (International Statistical Classification of Diseases and Related Health Problems
) for diseases. We used a python script to extract data and insert them in database. 
##wikidata.org API
wikidata.org was used to extract all diseases names from Disease Ontology ID, the wikipedia link used for dbpedia interogation , using sparql queries. 
wikidoc.org API was used to extract symptoms for a specific disease.
##DBpedia.org was used to extract following:
name and description of a specific disease using the IDC-10 code
the specialty of a disease
the image of a disease :)
##The World Factbook:
 Documents from https://www.cia.gov/library/publications/the-world-factbook/ to extract all the climates of the countries, the procent of obesity and death rate from pdf files. 

On the main page you can search a disease by the name and you can see 3 tops:
- most searched diseases ( when someone searches a disease an entry will be saved in the database )
- common cause of death :  most frequently diseases 
- top users


 

We used using VDS.RDF Library so we can use sparql queries. The following query takes description and name of a disease according to the ICD-10 code
quer= @"SELECT * WHERE {
                            ?url <http://dbpedia.org/ontology/icd10> ?ID.
                            ?url rdfs:labac ?name.
                            ?url <http://dbpedia.org/ontology/abstract> ?description.
                            filter regex(str(lcase(?ID)), concat(lcase('" + disease.Key[0] + "'), '[" + disease.Key[1] + "][0-9][.]?[0-9]?') )" +
                           "filter(langMatches(lang(?name), 'EN'))" +
                           "filter(langMatches(lang(?description), 'EN'))" +
                           "} limit 1";

We used the filter regex and  regulat expression so we can take all the results that have the codes between a range.

## Raml
We used the RAML file to create specific controllers with get and post methods to implement the rest api. Like that we can use get and post methods to make communcation between client and the database.