
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_3 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---


---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_3 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

## Use case summary
* Title: Greater granularity in PQRS published benchmarks
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/3
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=3)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-3

## Description
* Need for greater granularity in PQRS published benchmarks.  The benchmarks are currently derived from the aggregation of quality data submitted through multiple data collection methods, but it would be helpful if in addition the data from each collection method were used to calculate separate benchmarks for that collection method (e.g. set of benchmarks for data collected through GPRO registry, set of benchmarks for data collected through individual EP registry, CMS claims, etc.). 

* It is also helpful to understand, which providers are absent.  In other words, for providers who are eligible for MU which ones didn't submit


## Value
* **Value to customer**: Will be able to provide greater and more actionable insights to the healthcare providers.
* **Value to industry/public**: The value of this is to enable additional insights into the relative data quality and measure performance of different data collection methods, thereby improving our understanding of how to more accurately and effectively measure care delivery and patient safety risks.  
- Reduces providers’ administrative costs.  
- Leaves more time and resources to patient care
- Impact: Decide which method of reporting to choose

## Customer
* SA Ignite

## Current data and limitation
* **Data source:** [Prior Year “PQRS Measures” Benchmarks](http://www.cms.gov/Medicare/Medicare-Fee-for-Service-Payment/PhysicianFeedbackProgram/Downloads/PY2014-Prior-Year-Benchmarks.PDF)
* **Challenge:** Aggregates across all reporting methods (Claims, Registry, EHR, Measures Group, GPRO Web Interface), but there's no source data to enable drill down. 

## Specifications

* **Fields:** 
   - Measure name
   - PQRS #
   - NQF # (opt)
   - CMS eMeasure # (opt)
   - mean
   - standard dev
   - performance year

* **Format:** 
   - CSV format via download or API, rather than PDF

* **Update frequency:** 
   - Make avail in Q2, rather than Nov.  Because can’t do much in Nov for prior year.  (PQRS measures due 3/31)

* **Joins between datasets:** N/A
