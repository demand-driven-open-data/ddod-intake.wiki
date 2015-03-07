## Use case summary
* Title: Greater granularity in PQRS published benchmarks
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/3
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=3)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-3

## Description
* On Value-Based Payment Modifier (VBM) reporting, provide the quality composite and cost composite scores by group (as identified by name and headquarters location and 1:1 with tax ID) for each performance year.  Provide for all groups.  Currently, these scores are only available within each group's private QRUR report. 

## Value
* **Value to customer**: Important to deliver insights for provider customers and assist in MU attestation.
* **Value to industry/public**: 
   - Greater transparency to provider quality and cost rankings is valuable for consumer choice.
   - Provide earlier and greater visibility into metrics.  Added value of peer pressure.

## Customer
* SA Ignite

## Current data and limitation
* **Data source:** SRUR (Quality and Resource Use Report)
* **Challenge:** Scatter plot along cost composite and quality composite metrics shows 1200 blue dots representing groups.  But source data for the plots isn't provided, making it impossible to do analytics against peers and other factors.  

## Specifications

* **Fields:** 
   - TIN (pseudo-id)
   - Performance year
   - Standardized Quality composite score -- QCS Based on national level
   - Average Quality composite score -- QCS Based on individual score (Needs to be added)
   - Cost composite score

* **Update frequency:** 
   - Make avail in Q2, rather than Nov.  Because can’t do much in Nov for prior year.  (PQRS measures due 3/31)

* **Joins between datasets:** N/A