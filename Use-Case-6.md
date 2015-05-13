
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

## Use case summary
* Title: Consolidated reporting of medical device recalls
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/6
* Activity log: [DDOD activity log for use case #6](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=6 order by B)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-6

## Description
* Need "single source of truth" for medical device recalls, rather than trying to reconcile between the two data sources.
* Solution alternative #1: Provide single, consolidated source
* Solution alternative #2: Enable exact linking:
    - Provide unique recall ID to link data from these two sources.  
    - Provide standardized, consistent product name or registered device key (such as PMA # or 510(k) #)


## Value
* **Value to customer**: Helps hospitals catch devices in their inventory that have been recalled and prevent them from buying potentially unsafe ones.  Also, suggests equivalent or substitute products as replacements.
* **Value to industry/public**: Improve outcomes and patient safety by lowering probability of hospitals being unaware of devices have been recalled.  


## Customer
* Procured Health: Provides outcomes-driven device acquisition and management to hospitals

## Current data and limitation

### Data source #1
* **Data source:** [Enforcement Reports](http://www.fda.gov/Safety/Recalls/EnforcementReports/default.htm) (weekly, incremental, XML feed)
   - Fields provided: Product Type, Event ID, Status, Recalling Firm, City, State, Country, Voluntary/Mandated, Initial Firm Notification of Consignee or Public, Distribution Pattern, Recall Number, Classification, Product Description, Code Info, Code Info (Continued),  Product Quantity, Reason for Recall, Recall Initiation Date, Report Date
* **Challenges:**
   - Available via OpenFDA API, but the "Beta" disclaimer makes it risky to commercially rely on
   - OpenFDA provides the same fields as the Enforcement Report (downloadable CSV), but lacks links to the Recall database

### Data source #2
* **Data source:** [Medical Device Recalls](http://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfRES/res.cfm) database (search & scrape via HTML)
    - (Caution: To avoid confusion, refer to the "Medical Device Recalls" system as the **Recall** database.  Don't use "MDR", which references Medical Device Reporting for adverse events.)
* **Challenges:**  
    - Medical Device Recalls can be downloaded as XLS or CSV files, but **only 500 records** can be downloaded per file.
    - The alternative is **scraping** paginated HTML on the website, but that's a fragile and inefficient process.
    - The recall history only goes back to **November 2002**.  Earlier history is valuable.
    

### Overall Problem
* Data is inconsistent and difficult to reconcile between the 2 sources.  Need "single source of truth".
* Solution: 
    - Provide unique recall ID to link data from these two sources.  
    - Provide standardized, consistent product name or registered device key (such as PMA # or 510(k) #)
    - Though both datasets use a "z-number" as an identifier, the URL for the recall page has a different ID number which is not the z-number.  There's no unique key that maps the two.  
        
 

## Specifications
* **Fields:** 
   - Unique recall ID to link data between these 2 data sources
   - Provide standardized, consistent product name or registered device key (such as PMA # or 510k #)
   - "Recall Number", "Recall Event ID"
   - z-number
* **Update frequency:** Weekly, same as existing Enforcement Reports
* **Joins between datasets:** _______
* **Procedural:** Remove "Beta" disclaimer from OpenFDA API.  Or at least specify a target data for this to happen.
* **Lag time:** 
    - Specify how long it takes a recall that has been reported to the FDA to be shared via the enforcement report.
    - Or eliminate the lag by posting the recall immediately once it has been reported to the FDA 
* **Time frame / history:** Make all history available, if possible.  Now only back to June 2012.

