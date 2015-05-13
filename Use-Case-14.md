
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_14 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

# Use case
Use Case #14: Need ability to link NPI and PECOS datasets
* Use case status: [Issue 14](https://github.com/demand-driven-open-data/ddod-intake/issues/14)
* Use case solution: [[Solution 14]]

## Description
Need ability to link NPI and PECOS datasets and compare against the address information on the claims in utilization data.

## Value
1. This base level of information accuracy is a prerequisite before a patient can do even a basic search (let alone one with insurance info, cost, quality, etc.)  This is widely acknowledged, and every healthcare stakeholder participates, commonly through purchasing this data from the AMA or vendors like enclarity.  _[source: Reed Mollins @ Doctor.com]_
2. The provider data most sought is the PECOS data.  That data has not yet been released by CMS.  One important use case that would be enabled by exposing PECOS data via webservice is that Medicaid groups or other payers could  quickly ascertain if a provider is a Medicare provider, thus making the vetting/screening process much simpler for many providers. _[source: Alan Viars at CMS's Modernizing NPPES project]_

## Customer
Publishes quality metrics and reviews on doctors for use by patients.  Also provides useful contact and background information.

## Current data and limitation
**NPI** download: http://nppes.viva-it.com/NPI_Files.html.  
**PECOS** data is not publicly available

**Challenge:** 
* It’s difficult to match across these datasets and not clear how to resolve discrepancies in addresses. Doctors don’t update their NPI listings, but CMS pays the bills and they get sent to addresses, so the claims have additional address info.
* An NPPES program called "Connections" via I&A (Identity & Access) System may enable 3rd parties to update NPPES and PECOS.  But it's not obvious how to sign up.

## Specifications
* **Fields:** NPI number, address1, address 2, city, zip, phone, fax
* Update frequency: quarterly or yearly

## Associated issues
https://github.com/demand-driven-open-data/ddod-intake/issues/14
