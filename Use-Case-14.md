# Use case
Use Case #14: Need ability to link NPI and PECOS datasets

## Description
Need ability to link NPI and PECOS datasets and compare against the address information on the claims in utilization data.

## Value
This base level of information accuracy is a prerequisite before a patient can do even a basic search (let alone one with insurance info, cost, quality, etc.)  This is widely acknowledged, and every healthcare stakeholder participates, commonly through purchasing this data from the AMA or vendors like enclarity.

## Customer
Publishes quality metrics and reviews on doctors for use by patients.  Also provides useful contact and background information.

## Current data and limitation
**NPI download:** http://nppes.viva-it.com/NPI_Files.html

**Challenge:** It’s difficult to match across these datasets and not clear how to resolve discrepancies in addresses. Doctors don’t update their NPI listings, but CMS pays the bills and they get sent to addresses, so the claims have additional address info.

## Specifications
* **Fields:** NPI number, address1, address 2, city, zip, phone, fax
* Update frequency: quarterly or yearly

## Associated issues
https://github.com/demand-driven-open-data/ddod-intake/issues/14