
---
<br />
<br />
# This wiki has been moved to http://hhs.ddod.us/wiki/Use_Case_12 

**Make changes only at the new wiki location.  Any changes made here will be lost when the wiki is archived.**
<br />
<br />
<br />
<br />

---


### Identified issues
* 

### Solutions

* Partial solution
   - Go to [FDA Data Dashboard](http://govdashboard.fda.gov/)
   - Click [Summary Reports and Trends](http://govdashboard.fda.gov/public/dashboards?id=143)
   - Click on histogram bar corresponding to the year and center (CDRH for medical devices)
      - For example [CDRH for 2013](http://govdashboard.fda.gov/public/dashboards?id=148&t[148][Center][o]=equal&t[148][Center][v][0]=CDRH&t[148][Center][ddf]=1&bc=143,148)
   - [Filter by District Decision = OAI* wildcard](http://govdashboard.fda.gov/public/dashboards?id=148&t[148][Center][o]=equal&t[148][Center][v][]=CDRH&t[148][Center][ddf]=1&t[148][District+Decision][o]=wildcard&t[148][District+Decision][v]=OAI*&bc=143%2C148)
   - Click on FEI number to pull up Establishment Profile
     - An example [Establishment Profile with OAI decision](http://govdashboard.fda.gov/public/dashboards?id=132&t[132][FEI%20Number][o]=equal&t[132][FEI%20Number][v][0]=3001451326&t[132][FEI%20Number][ddf]=1&bc=143,148,132)
     - Note that in 2013, there were < 200 OAI inspection indications for CDRH (medical devices)
   - Look for "Compliance Actions" counts for: Warning Letters, Injunctions, Seizures

* Limitations:
   - There's no way to query for all seizures in CDRH.  You have to navigate to each of 200 OAI records.
      - The planned "Smart Search" feature may allow for this capability, but there's no firm delivery date.  Perhaps in 2016.
   - It doesn't specify the number of devices actually seized, only the number of seizure events.
   - The original request was to identify devices **turned in**, not specifically seized
