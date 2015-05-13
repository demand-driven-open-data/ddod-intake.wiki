
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_16 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---

# Use case
Use Case #16:

* Title: 3rd party updating of NPPES
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/16
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=16)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-16

## Description
1. I&A credential setup is not clear.  After the initial account creation, there is zero explanation on next steps (and the video about surrogates and connections is that dead link i shared in my last note).
2. The "Connections" program is not well documented.  It was unclear to me how I could submit the data, what I had to do to authenticate, basically everything.  Not clear what a 3rd party can do with provider daata.  There's no information about method to modify data (such as web form, API, upload, email, fax, etc.)
3. The data model is very limited and doesn't support the complexity of real world scenarios.  Basically, a single provider has a single practice location. This is obviously not how the real world looks. I would recommend a many-to-many relationship between people and places, and include a flag for "formerly" so that you can maintain a history of movement and changes. We can talk more thoroughly on this later.

## Value
* **Value to customer**: This capability would be a significant value-add for the provider groups who see the existing update process as too onerous.
* **Value to industry/public**: NPPES is out of date and often incorrect.  This information gets propagated to many other systems and applications on a regular basis, causing confusion for patients and administrative overhead for the industry.

## Customer
* Doctor.com

## Current data and limitation
* **Data source:** NPPES
* **Challenge:** _______

### Questions that need to be answered
These questions are intended for 3rd party surrogate organizations to keep provider information up to date in the NPPES system.

1. Is there specific paperwork we need our clients to sign that give us authorization to jointly update their NPPES listing?

2. Is there any specific paperwork that would be required for them to revoke that authority in the case that we part ways?

3. Have there ever been any issues of liability that have arisen from a relationship like this?

4. What are the various ways that we can streamline the process of claiming and updating the listings (ie. Can we have a single login connected to all of the clients?  Is there a standard fax form we can use? etc.)

5. How can we get an end-to-end walkthrough of the process?


## Specifications
* **Fields:** _______
* **Update frequency:** _______
* **Joins between datasets:** _______
