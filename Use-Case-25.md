
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_25 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

## Use case summary
* Title: History for structured product labels
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/25
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=25 ORDER BY B)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-25

## Description
 * OpenFDA lacks historical product labels / indications
 * To access historical label revisions, rxData currently relies on Structured Product Labeling (SPL) public use files.  
 * They may also look at XML format files at AccessData.fda.gov, specifically: http://www.accessdata.fda.gov/spl/data/[SPL_document_id].xml   (See [SPL
Implementation Guide](http://www.fda.gov/downloads/ForIndustry/DataStandards/StructuredProductLabeling/UCM321876.pdf))
 * Another limitation is that OpenFDA API response is missing HTML formatting markers, such as line breaks


## Value
* **Value to customer**: Looking at pharmaceutical market access in context of changing labeling information
* **Value to industry/public**: Understand labeling changes, applicable across pharmaceutical industry


## Customer
* rxData


## Current data and limitation
* **Data source:** SPL XMLs, AccessFDA database, OpenFDA Label API
* **Challenge:** Each source has only part of the information needed


## Specifications
* **Fields:**
   - SPL Set ID
   - PDF link
   - BLA number and supplement number
* **Update frequency:** 
* **Joins between datasets:** SPL XMLs, AccessFDA database, OpenFDA Label API
