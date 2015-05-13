
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_29 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

## Use case summary
* Title: Connect Physician ID in Open Payments to NPI
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/29
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=29 ORDER BY B)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-29

## Description
* Open Payments records uses: Physician IDs and Physician Profile IDs  These appear to be sequential integers unrelated to NPI's used in other datasets.  
* **Need:** NPI's should be provided in order to match across other datasets.

## Value
* **Value to customer**:
* **Value to industry/public**: Provider cost/quality analytics by provider across datasets

## Customer
* Waldo Jaquith / Hunch Analytics

## Current data and limitation
* **Data source #1:** Open Payments Data: https://openpaymentsdata.cms.gov/
   - See [Data model](http://www.cms.gov/OpenPayments/Downloads/OpenPaymentsDataDictionary.pdf) section "Physician Profile Supplemental File"
   - Downloads are available for the same fields: http://www.cms.gov/OpenPayments/Explore-the-Data/Dataset-Downloads.html
* **Challenge:**
   - Missing NPI.  (Looks like it uses an abstract ID from Ruby on Rails app.)  May be hard to match on name, location, and specialty taxonomy.  Since NPPES entries are often outdated, name and location may likely have changed.  And specialty taxonomy has not been consistently specified.
   - It's not clear where the data is sourced from.  For example, does it come from NPPES, PECOS, etc.  This could help indicate how to retrieve the NPI.

* **Data source #2:** [Medicare Individual Provider List](https://data.cms.gov/dataset/Medicare-Individual-Provider-List/u8u9-2upx)
* **Challenge:**
   - On one hand, this data comes from PECOS and should be more up to date than NPPES data
   - But only a few fields provided.  It's missing NPI or much other useful info.

## Specifications
* **Fields:** _______
* **Update frequency:** _______
* **Joins between datasets:** _______
