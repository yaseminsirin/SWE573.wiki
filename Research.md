Welcome to the SWE573 wiki!


1. What is Git?
Git is a system that keeps track of changes in files. It is mainly used for software projects. With Git, you can save versions of your work, go back to old versions if needed, and work together with other people on the same project without losing progress.
2. Notes from “Git For Ages 4 and Up”
The video explains Git in a simple way. The main ideas I understood are:
Every commit is like saving a picture of the project at that time.
Branches are useful for trying new things without changing the main work.
Merging is putting work from different branches together.
Git always keeps the history, so nothing is really deleted.
3. What is Wikidata?
Wikidata is a place where structured data is stored and shared. It works together with Wikipedia, but the difference is that the information is in a form that computers can also read and use. It helps connect information across many languages and projects.

API Test with 
SELECT ?game ?gameLabel ?developerLabel ?publicationDate
WHERE {
  ?game wdt:P31 wd:Q7889.   # video game
  ?game wdt:P400 ?platform. # platform
  VALUES ?platform { wd:Q48493 wd:Q94 } # iOS or Android
  
  OPTIONAL { ?game wdt:P178 ?developer. }        # developer
  OPTIONAL { ?game wdt:P577 ?publicationDate. }  # publication date
  
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
LIMIT 50