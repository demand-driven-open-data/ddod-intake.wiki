
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_26 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

## Use case summary
* Title: Analyze drug cost trends from filled Medicare Pard D prescriptions
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/26
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=26 ORDER BY B)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-26

## Description
 * Needs access to [Part D Drug Event File (PDE)](http://www.resdac.org/cms-data/files/pde) for cost transparency to pharmacies and patients
   - The PDE data contain prescription drug costs and payment data that enable CMS to make payments to the plans and otherwise administer the Part D benefit.  When a beneficiary fills a prescription under Medicare Part D, a prescription drug plan sponsor must submit a record to CMS.  The PDE data are not the same as individual drug claim transactions but are extracts using CMS-defined standard fields.

## Value
* **Value to customer**: Central to operations for drug cost comparisons for use by pharmacists and consumers
* **Value to industry/public**: Multiple companies are looking how to better manage costs

## Customer
* [rxData](http://www.rxdata.net/) (Github [@rxdata](https://github.com/rxdata)): Comprehensive, on-demand access to pharmaceutical pricing
* [iMedicare](https://imedicare.com/) (Github [@imedicare](https://github.com/imedicare)): Helps pharmacists acquire and retain customers, while saving them money

## Current data and limitation
* **Data source:** Data resides in ResDAC, specifically CCW 
* **Challenge:** 
   - ResDAC is limited to non-profit research
   - ResDAC says to expect 3-4 month delay for request fulfillment, too late for these purposes.  Customer reports that data they obtained 
   - ResDAC data is refreshed monthly, not frequently enough for these purposes
   - Potentially incomplete datasets:

      > "It is released monthly but often with data far longer than a month ago. It misses certain drugs and plans, or formularies can be incorrect. I can come up with some specific examples from the past."

## Specifications
* **Fields:** 
   - encrypted event #
   - encrypted beneficiary ID
   - 9 cost/payment fields
   - "drug costs and payment data and DIR fees charged to the pharmacy"
* **Update frequency:**
   - At least bi-weekly, ideally weekly
* **Lag time:**
   - No older than one refresh period.  But ideally, no older than the date of refresh.  
