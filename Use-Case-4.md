# Use case
Use Case #4: Make VBM (Value-Based Payment Modifier) reporting for all groups publicly available
* Status: [Issue #4](https://github.com/demand-driven-open-data/ddod-intake/issues/4)
* Solution: 

## Description
* Currently a provider can only see their own metrics in QRUR reports.  So providers can't do any benchmarking and comparison across their peer groups.
* It is also helpful to understand, which providers are absent.  In other words, for providers who are eligible for MU which ones didn't submit

## Value
* **Value to customer**: Will be able to provide greater and more actionable insights to the healthcare providers.
* **Value to industry**: _____
* **Value to public**: _____

## Customer
* _____

## Current data and limitation
* **Data source:** Example: [Sample 2013 Quality and Resource Use Report](http://www.cms.gov/Medicare/Medicare-Fee-for-Service-Payment/PhysicianFeedbackProgram/Downloads/2013-Sample-QRUR.PDF)
[[images/composite_cost_quality_in_QRUR.png]]

* **Challenge:** _______

## Specifications
* **Fields:** 
    - Unique name + HQ address (As proxy for TIN)
    - TIN
    - Quality composite score
    - Cost composite score
* **Update frequency:**
    - Improve lag time: Make avail in Q2, rather than Nov.  Because can’t do much in Nov for prior year.  (PQRS measures due 3/31)
* **Joins between datasets:**
    - Recognizing that TIN must be kept private, another unique identifier is needed for metrics in QRUR reports

## Associated issues
https://github.com/demand-driven-open-data/ddod-intake/issues/4

## Activity log
* ______

