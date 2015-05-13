
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_6 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

## Solution summary
* Title: Consolidated reporting of medical device recalls
* Use case: https://github.com/demand-driven-open-data/ddod-intake/wiki/Use-Case-6

### Understanding the data sources described in use case
* RES (Recall Enterprise System) is the internal system of record for the ORA (Office of Regulatory Affairs) organization
* Relation to Enforcement Reports 
   - Enforcement Reports are currently being manually generated from RES on a weekly basis
   - Eventually, Enforcement Reports will be auto-generated from RES on a more frequent basis


### Short-term Recommendation #1
* Until auto-publication interface is available, use the following steps
* Start with Enforcement Reports and pull list of recalls
* Download the CSV version which contains 18 fields.  Be sure to capture the Recall #.
* If more RES fields are needed (such as Product Classification, Product Code, FDA Determined Cause, Action), go to the [Medical Device Recalls (Recalls)](http://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfRES/res.cfm) application site and query it by the Recall # obtained from Enforcement Reports 
   - You will have to scrape the HTML, rather than download, because the download: 
      - Is limited to 500 records
      - Has only 6 fields (Recall Number, Trade Name/Product, Recall Class, Date Posted, Recalling Manufacturer, Reason for Recall) -- Compared to approx 22 total via the web interface


### Short-term Recommendation #2
* Submit a FOI request to request recall data needed
* Instructions to submit a FOI request can be found here: http://www.fda.gov/RegulatoryInformation/FOI/HowtoMakeaFOIARequest/default.htm


### Short-term Recommendation #3
* In relation to the long term solution outlined below...  (Details still need to be worked out with the data owners)
   - Consider getting involved with pre-release validation  
   - Consider requesting information about future data model and other specifications  
   - Consider requesting to be updated if release schedules or delivery status change



### Long term solution
* Solution: Auto-Publication of recall records
* Audience: Publicly accessible website to access recall records published directly from RES and an API is in the works
* Fields available: Eventually the auto-publication project will allow access to all publicly accessible fields from RES
* Availability date:  Planned first release in May 2015 
* Refresh frequency: It would also be up to date and real-time
* History: Data will go back to the mid-2012
