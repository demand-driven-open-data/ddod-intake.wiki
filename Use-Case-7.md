## Use case summary
* Title: NDI (National Death Index) for linking on outcomes research
* Work item: https://github.com/demand-driven-open-data/ddod-intake/issues/7
* Activity log: [DDOD activity log for use case](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT B, D, E, F where A=7)
* Solution: https://github.com/demand-driven-open-data/ddod-intake/wiki/Solution-7

## Description
* PCORnet funded outcomes research often relies on NDI for mortality events not captured within the medical system
* Example: ["Aspirin trial"](http://www.pcori.org/sites/default/files/PCORI-PFA-2015-Winter-Aspirin.pdf):  Optimal
maintenance dose of aspirin for secondary prevention of coronary artery disease (CAD) 
* Example: Comparative Effectiveness of Liver Transplant Strategies for End-Stage Liver Disease Patients on Renal Replacement Therapy

## Value
* **Value to customer**: Necessary to have complete data to conduct the research.  Mortality events outside of healthcare setting don't always get captured.
* **Value to public**: Useful many comparative effectiveness research studies, regardless whether funded by PCORI


## Customer
* PCORnet CDRN [CAPriCORN](http://www.pcori.org/research-results/2013/chicago-area-patient-centered-outcomes-research-network-capricorn) 
* [Northwestern Transplant Outcomes Research Collaborative (NUTORC)](http://nutorc.org/site/nutorc-accomplish/grants/)
* Others involved in conversation
   - Abel Kho at Northwestern University
   - Lesley Curtis at Duke University
   - Maryan Zirkle at PCORI
   - Christine Dymek at HHS/ASPE
   - Delton Atkinson, Director at NCHS Division of Vital Statistics
   - Paula Braun, Entrepreneur-in-Residence at CDC

## Current data and limitation
* **Data source:** NDI is a program of NCHS (National Center for Health and Statistics) out of CDC
* **Challenge:** Insufficient lag time, refresh rate

## Specifications
* **Frequency:** Data should be loaded at 6 month intervals
* **Latency:** 60-90 day lag maximum
* **Linking:** Need ability to link to EHR records on name, birthdate, gender
* **Challenges:** A previous project -- FDA Mini-Sentinel --  has found obtaining NDI data to be a lengthy and expensive process. 


## Associated issues
https://github.com/demand-driven-open-data/ddod-intake/issues/7

## Activity log
* [DDOD activity log for use case #7](https://docs.google.com/spreadsheets/d/1acv8kB-HTtMxvuM7HPtMrNx6vIqjpWvjeAUCRoVS_-4/gviz/tq?gid=0&pli=1&tqx=out:html&tq=SELECT+B,%20C,%20D,%20E,%20F%20where%20A%3E7)
