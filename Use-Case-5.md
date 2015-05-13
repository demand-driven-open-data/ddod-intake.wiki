
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_5 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

## Use case summary
* Title: Consolidated registry of marketed medical devices
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/5
* Activity log: [DDOD activity log for use case #5](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=5 order by B)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-5


## Description
* Find ways to consolidate multiple data sources (MDR, PMA, 510(k), R&L) in order to build a list of all marketed medical devices
* Currently this is possible only via FOIA requests.  There have already been multiple requests for this data at regular refresh intervals.


## Value
* **Value to customer**: Needed for core services on medical device insights provided to hospitals
* **Value to industry/public**: Important to take cost out of the system.  Hospitals struggle to understand available substitutes for a given device  Similar to role as Orange Book in pharma.


## Customer
* Procured Health: Provides outcomes-driven device acquisition and management to hospitals

## Current data and limitation
* **Data source:** PMA, 510(k), R&L (Registration and Listing datasets)
* **Challenges:** 
    - A single marketed product often has multiple 510(k)s
    - A PMA might represent multiple marketed products over the course of the evolution of the device
    - 510(k) and PMA downloads only include class II and III devices, omitting class I
    


## Specifications
* **Access method:** FDA already has an **internal** database (that can be queried via FOIA request) of "registered devices" that de-dupes all data sources and includes class I devices.  Provide either:
   - Download files in CVS format, refreshed monthly
   - API, perhaps via OpenFDA
* **Fields:**
   - All identifying fields: FEI, UDI, 510(k) #, PMA #
       - Ideally provide UDI as soon as it's available, since it will help hospitals cross-ref devices much more accurately
   - reg_key
   - own_op_num (FK to the owner/operator file)
   - submission_nbr (filing num)
   - product_code (3 digit code -- see the FDA’s product code download)
   - pref_name
   - prop_name (product name)
   - description
* **Update frequency:** Monthly
* **Joins between datasets:** _______


