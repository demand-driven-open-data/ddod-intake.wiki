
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

## Solution summary
* Title: Consolidated registry of marketed medical devices
* Use case: https://github.com/demand-driven-open-data/ddod-intake/wiki/Use-Case-5
* Issue: Need a consolidated, consistent source of marketed device listings, including
    - Data from: PMA, 510(k), R&L (Registration and Listing datasets)
    - Identifying fields: FEI, UDI, 510(k) #, PMA #
    - Capture of Class I devices, which don't require a 510(k) or PMA


## Short Term Solution
* [](#foia-short-term)FOIA requests
   - Be specific in FOIA requests, including fields requested, format, time range
      - See list of all available fields on [Medical Device Registration and Listing website](http://www.fda.gov/MedicalDevices/DeviceRegulationandGuidance/HowtoMarketYourDevice/RegistrationandListing/ucm134495.htm) or [spreadsheet of API fields being considered for release](https://docs.google.com/spreadsheets/d/117j75ihkLBjnt0eOUddqHGPT8wHdAszF6hroRTq5RJo) 
      - Note that company confidential fields may be withheld due to regulatory constraints.  For example: contract manufacturer, sterilizer and foreign private label distributors.
   - Ask specifically for the **CDRH/OC/DAPO/RRB branch** to execute the requests and that it be pulled from the DRLM database
      - DRLM (Device Registration and Listing Module) is the consolidated system of record.  It's part of the FDA Unified Registration and Listing System (FURLS) and is administered by the Division of Analysis and Program Operations.
      - For maximum consistency, consider asking for the same individual to run the query as last time
* Obtain Class I devices via downloads at http://www.fda.gov/MedicalDevices/DeviceRegulationandGuidance/HowtoMarketYourDevice/RegistrationandListing/ucm134495.htm.
* Get involved in pre-release testing of the upcoming releases to openFDA and R&L described in the Long Term Solution below


## Long Term solution

Solution #1:
* Access method: API via openFDA.gov
    - Goal is for CDRH portion of openFDA to move out of Beta phase into production by end-of-year 2015 (per Ann Ferriter)
* Target release date: Before June 2015
* Data source: System of record is Device Registration and Listing Module (DRLM), which is part of the FDA Unified Registration and Listing System (FURLS)
* Fields: Will include 510(k) and PMA numbers
* It will include Class I devices

Solution #2:
* Access method: web access with search capability and text file download  (Similar to existing R&L access)
* Target release date:
    - Occurring in parallel with Solution #1
    - Dependency: Comment period on the draft guidance for “Transfer of a Premarket Notification (510(k)) Clearance” is over and the final guidance issued
* Fields: Will include 510(k) and PMA numbers
   - Other potential fields being evaluated for inclusion: [spreadsheet of API fields being considered for release](https://docs.google.com/spreadsheets/d/117j75ihkLBjnt0eOUddqHGPT8wHdAszF6hroRTq5RJo)
   - "...UDI won't be included at this point as there is not yet much data in the GUDID database and it is not yet validated or cross-referenced with other databases at the center. We will continue to evaluate the GUDID database and we look forward to being able to integrate the UDI number."
   - Include owners of 510(k)s and PMAs
   - Exclude PMA or 510(k) contract manufacturers and sterilizers or foreign private label distributors, because that information is considered company confidential and non-releasable data per 21 CFR 807.37.
* It will include Class I devices
