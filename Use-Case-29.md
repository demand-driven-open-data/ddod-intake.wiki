## Use case summary
* Title: Connect Physician ID in Open Payments to NPI
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/29
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=29 ORDER BY B)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-29

## Description
* Open Payments records uses: Physician IDs and Physician Profile IDs  These appear to be sequential integers unrelated to NPI's used in other datasets.  
* **Need:** NPI's should be provided in order to match across other datasets.

## Value
* **Value to customer**: _____
* **Value to industry/public**: _____

## Customer
* Waldo Jaquith / Hunch Analytics

## Current data and limitation
* **Data source:** Open Payments Data: https://openpaymentsdata.cms.gov/
* **Challenge:**
   - Missing NPI.  (Looks like it uses an abstract ID from Ruby on Rails app.)
   - It's not clear where the data is sourced from.  For example, does it come from NPPES, PECOS, etc.  This could help indicate how to retrieve the NPI.

## Specifications
* **Fields:** _______
* **Update frequency:** _______
* **Joins between datasets:** _______
