## Data availability
### Via ResDAC
* Part D Event data can be accessed through ResDAC's [CCW](https://www.ccwdata.org) (Chronic Condition Warehouse)
* Limitation: Data is refreshed annually and there's a year lag time.  (For example, 2014 data will not be available until end of 2015.)  -- Based on conversation with ResDAC
* The fields available are: https://www.ccwdata.org/cs/groups/public/documents/datadictionary/data_dict_pde.xls

### Monthly/Quarterly Formulary, Pharmacy, Pricing files 
* [Prescription drug files](http://www.cms.gov/Research-Statistics-Data-and-Systems/Files-for-Order/NonIdentifiableDataFiles/PrescriptionDrugPlanFormularyPharmacyNetworkandPricingInformationFiles.html) are made available monthly and quarterly by CMS for purchase.  
* Potentially relevant files:
   * Formulary File - Formulary details for each plan including NDCs, Tier Level, and indicators for Step Therapy, Quantity Limits, and Prior Authorization.
   * Beneficiary Cost File - Plan level cost sharing details for preferred, non-preferred and mail order network pharmacies.
   * Pharmacy Network File - NABP numbers for each network pharmacy including preferred, retail, and mail order indicators.
   * Pricing File - Included in the quarterly file, plan level average monthly costs for formulary Part D drugs.
* Limitations:
   * Not readily available.  Must fill out [request form](http://www.cms.gov/Research-Statistics-Data-and-Systems/Files-for-Order/NonIdentifiableDataFiles/Downloads/PUFOrderFormWorksheet.zip). 
   * Inconvenient format: CD ROM, instead of online.  Also adds lag time.
   * Not free. 
      * "Monthly - Prescription Drug Plan Formulary and Pharmacy Network Files":  $250.00 per month  
      * "Quarterly - Prescription Drug Plan Formulary, Pharmacy Network, and Pricing Information":  $750.00 per quarter
 

### Public use files
* For 2008: Basic Stand Alone (BSA) Prescription Drug Events (PDE) Public Use File (PUF) http://www.cms.gov/Research-Statistics-Data-and-Systems/Statistics-Trends-and-Reports/BSAPUFS/BSA_PDE_PUF.html
   > This is a Public Use File for Prescription Drug Events drawn from the 2008 Beneficiary Summary File of Medicare beneficiaries enrolled during the calendar year 2008, and their associated Medicare claims. The most important aspects of this file are as follows, 1. 5 percent simple random sample drawn without replacement from 100 percent 2008 Beneficiary Summary File. 2. This sample is disjoint from the existing 5 percent CMS Research Sample and the other 2008 PUFs. 3. Sample contained 2,392,893 unique beneficiaries of which 1,265,691 had at least one PDE. There were 51,905,367 PDE in the initial sample file.
   - Already [indexed](http://www.healthdata.gov/data/dataset/basic-stand-alone-medicare-prescription-drug-events-puf) on HealthData.gov


* [CMS 2008-2010 Data Entrepreneurs Synthetic Public Use File](http://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/index.html)
    > The DE SynPUF is built from a 5 percent random sample of Medicare beneficiaries in 2008 and their claims from 2008 through 2010. The DE SynPUF contains five types of data, Beneficiary Summary, Inpatient Claims, Outpatient Claims, Carrier Claims, and **Prescription Drug Events**. Each file contains the same variables across years.
   - Already [indexed](http://www.healthdata.gov/data/dataset/cms-2008-2010-data-entrepreneurs-synthetic-public-use-file)
   - Can be used to:
      1.  allow data entrepreneurs to develop and create software and applications that may eventually be applied to actual CMS claims data;
      2. train researchers on the use and complexity of conducting analyses with CMS claims data prior to initiating the process to obtain access to actual CMS data; and,
      3. support safe data mining innovations that may reveal unanticipated knowledge gains while preserving beneficiary privacy.



## Issue: ResDAC is intended for non-profits

### Potential workaround for for-profits
* While ResDAC users must be [non-profit researchers](http://www.resdac.org/about-resdac), it's possible for for-profit companies to fund this research.  
   * In such a case, the principal investigator will sign the Executive Summary (["for-profit funder letter"]((http://www.resdac.org/cms-data/request/materials/profit-funding))) to attest that the funder will not be involved with the research and will only receive final results. CMS has developed specific language for this letter and the language in this letter cannot be modified.
  * ResDAC assists with the following Medicare and Medicaid-related data tasks:
     1. Understanding and interpreting Medicare and Medicaid program policies and coverage
     * Learning about the strengths, weaknesses, and applications of Medicare and Medicaid data
     * Understanding the creation of CMS's administrative data files and claims processing
     * Reviewing the methods of cohort identification and file specifications
     * Generating cost estimates and invoices for CMS data
     * Preparing a request for CMS data 


## Issue: Lag time
* "Plan for a minimum of 3-4 months between request submission and receipt of data." (Source: [Getting Started with Research Identifiable Data](http://www.resdac.org/sites/resdac.org/files/Getting%20Started%20with%20Requesting%20Research%20Identifiable%20Data%20(Slides).pdf))

## Issue: Cost
* There are costs associated with fulfilling ResDAC requests.  You are required to obtain the cost estimates and submit them with your study request.