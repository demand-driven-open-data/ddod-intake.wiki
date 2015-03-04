# Use case
Use Case #16:

* Title: 3rd party updating of NPPES
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/16
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=16)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-16

## Description
1. I&A credential setup is not clear.  After the initial account creation, there is zero explanation on next steps (and the video about surrogates and connections is that dead link i shared in my last note).
2. The "Connections" program is not well documented.  It was unclear to me how I could submit the data, what I had to do to authenticate, basically everything.  Not clear what a 3rd party can do with provider daata.  There's no information about method to modify data (such as web form, API, upload, email, fax, etc.)
3. The data model is very limited and doesn't support the complexity of real world scenarios.  Basically, a single provider has a single practice location. This is obviously not how the real world looks. I would recommend a many-to-many relationship between people and places, and include a flag for "formerly" so that you can maintain a history of movement and changes. We can talk more thoroughly on this later.

## Value
* **Value to customer**: _____
* **Value to industry**: _____
* **Value to public**: _____

## Customer
* Doctor.com

## Current data and limitation
* **Data source:** _____
* **Challenge:** _______

## Specifications
* **Fields:** _______
* **Update frequency:** _______
* **Joins between datasets:** _______
