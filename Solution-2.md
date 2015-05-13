
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_2 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---


---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_2 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---


### Identified issues
* NPPES/PECOS data model is not sufficient to describe current scenarios
    - [Reference: [Physician Compare Database Dictionary](https://data.medicare.gov/views/bg9k-emty/files/h7l0QrAdAmn9kPZ_wabQDjD9Ph-j0rWwR_ewuVlTJd8?filename=Physician_Compare_Downloadable_Database_Dictionary.pdf&content_type=application%2Fpdf%3B%20charset%3Dbinary)]

### Solutions

* Socrata (SODA) API access for **National Downloadable File** for [Physician Compare](https://data.medicare.gov/data/physician-compare):
  - Endpoint https://data.medicare.gov/resource/s63f-csi6.json
  - Instructions for SQL-like query (http://dev.socrata.com/docs/queries.html), which includes aggregation capabilities.  Or just specify filter (http://dev.socrata.com/docs/filtering.html). 
* An [API for NPPES](http://npi.io/) has been developed 2013-2014.  It has the ability to deliver data from a more complex data model in an understandable format.  However the it is not yet in production.  Perhaps Summer 2015.
