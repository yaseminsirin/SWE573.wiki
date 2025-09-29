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

API Test with Q80993
I tried the Wikidata API for the item Q80993, which is about software engineering.
When I opened the link:
https://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q80993&format=json
I got a JSON file as a result.

"labels": {
    "en": {"value": "Software engineering"},
    "tr": {"value": "Yazılım mühendisliği"}
},
"descriptions": {
    "en": {"value": "branch of engineering dealing with software"},
    "tr": {"value": "Yazılım ile ilgilenen mühendislik dalı"}
}
