
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_20 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

## Use case summary
* Title: NPI-TIN mapping for Meaningful Use reporting
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/20
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=20)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-20

## Description
* #1. Make it possible to measure performance of a provider group, even for physician-level MU metrics.  For each NPI (provider ID) show which TIN (org ID) that NPI falls under at the time of metric calculation. Currently, this can't be deduced from the elements in the [Public Use Files](http://www.cms.gov/Regulations-and-Guidance/Legislation/EHRIncentivePrograms/DataAndReports.html).
* #2. It's also valuable to know which NPIs were eligible for MU, but didn't submit to take advantage of it.  
   - Note: These NPIs could also have a hardship exception

## Value
* **Value to industry/public**: Org-level metrics creates organizational accountability for the performance of all their docs.  Knowing non-compliant NPIs within a TIN makes it possible to calculate success rate in MU attainment. 
   - Limitation: The lifetime value of this is only through 2017.  At that point, due to MU sunset phase-outs, only payment adjustment at NPI-level (not TIN) will be relevant.  (For example, if NPI works for 5 orgs, they don’t know where MU happens.)  
* **Value to customer**: Provide actionable insights to provider groups who sign up for the service.

## Customer
* SA Ignite

## Current data and limitation
* **Data source:** [Public Use Files](http://www.cms.gov/Regulations-and-Guidance/Legislation/EHRIncentivePrograms/DataAndReports.html) (broken into multiple zipped files, due to size): NPI, Program Year, Payment Year, Attestation Success Date, multiple core measures (with numerator and denominator)
* **Challenge:** 
   - #1. Doesn't show TINs to which these NPIs were mapped
   - #2. Shows only NPIs that attained MU.  We also want those who were eligible, but didn't submit.

## Specifications
* **Fields:** 
   - NPI
   - TIN (or proxy unique ID for it, name of provider org + state hq)
      - (It's acknowledged that an NPI can be mapped to multiple TINs at once)
   - snapshot date
* **Update frequency:** 12 months, same as reporting period
* **Joins between datasets:** _______
