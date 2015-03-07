## Use case summary
* Title: Make VBM (Value-Based Payment Modifier) reporting for all groups publicly available
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/4
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=4)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-4

## Description
* On Value-Based Payment Modifier (VBM) reporting, provide the quality composite and cost composite scores for each provider groups and performance year.  Currently, these scores are only available within each group's private QRUR report. So providers can't do any benchmarking and comparison across their peer groups.

## Value
* **Value to customer**: Important to deliver insights for provider customers and assist in MU attestation.
* **Value to industry/public**: 
   - Greater transparency to provider quality and cost rankings is valuable for consumer choice.
   - Provide earlier and greater visibility into metrics.  Added value of peer pressure.

## Customer
* SA Ignite

## Current data and limitation
* **Data source:** Example: [Sample 2013 Quality and Resource Use Report](http://www.cms.gov/Medicare/Medicare-Fee-for-Service-Payment/PhysicianFeedbackProgram/Downloads/2013-Sample-QRUR.PDF)
[[images/composite_cost_quality_in_QRUR.png]]

* **Challenge:** There's insufficient granularity to provide insights into which reporting method is advantageous for each situation and no way to get it from other sources.  Scatter plot along cost composite and quality composite metrics shows 1200 blue dots representing groups.  But source data for the plots isn't provided, making it impossible to do analytics against peers and other factors.  

## Specifications

* **Fields:** 
   - Unique name + HQ address (As proxy for TIN)
   - Performance year
   - Standardized Quality composite score -- QCS Based on national level
   - Average Quality composite score -- QCS Based on individual score (Needs to be added)
   - Cost composite score
 
* **Update frequency:**
    - Improve lag time: Make avail in Q2, rather than Nov.  Because can’t do much in Nov for prior year.  (PQRS measures due 3/31)

* **Joins between datasets:**
    - Recognizing that TIN must be kept private, another unique identifier is needed for metrics in QRUR reports
