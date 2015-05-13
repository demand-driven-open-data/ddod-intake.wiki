
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_24 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

## Use case summary
* Title: Mapping of NPI number to PubMed ID
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/24
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=24)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-24

## Description
* In order to relate the academic publications of a physician or other healthcare provider to all the other metadata available through other HHS offerings, it is necessary to have a convenient way to map the Pubmed ID (PMID) number of an article or other NLM author ID back to the physician. This information will help give broader insight into the publications and types of subject areas that a doctor or healthcare provider is involved in.


## Value
* **Value to customer**: W2O Group would use this dataset to combine with existing metadata on each physician to determine research thought leadership, and to determine which other physicians may be research collaborators
* **Value to industry/public**: Both industry and public ventures would benefit from increased transparency into what research papers are published by each physician, who they are collaborating with, and where their research funding is coming from (visible in the articles linked to in each PMID). 

## Customer
* W2O Group: Communications consulting to healthcare (including hospital systems, insurers, pharma/biotech, medical device, health IT, consumer health)

## Current data and limitation
What are the current data sources used to accomplish this and what are their limitations?
* **Data source:** _____ (?) <-- _Need data sources used, links and their limitations_ 
* **Challenge:** _______

## Specifications
Develop a database that lists a physician or healthcare provider NPI number, and correlates that with a comma delimited list of Pubmed IDs. This list should be generated dynamically from Pubmed, to provide the most up to date information possible.

* **Fields:** 
   - Pubmed ID
   - NLM author ID
   - NPI
   - Date generated
   - ___  semantic categorization of subject area  ___
* **Update frequency:** Monthly
* **Joins between datasets:** _______ (?)
* **Format:**  CSV download
