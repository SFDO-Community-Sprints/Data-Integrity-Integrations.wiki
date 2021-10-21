# Case study of a non-profit data improvement project in an inherited org

### Started by establishing the nature and scale of data issues. 
Classified into four categories:
* Duplicate data
* Inactive data 
* Inaccurate data
* Incomplete data
* Insecure Data

###  Metrics and measures
Identified important metrics and took baseline measures from which to track progress. E.g. identified the ‘key fields’ on accounts and contacts and measured how many records have all/none complete. 

### Prevention
* Run Health Check reports on a regular basis
* Run Optimizer report at least quarterly
* Reviewing Release Updates	
* Consider adding validations and automations
* Develop and implement a Data Hygiene Plan

For each issue category, planned possible strategies around ‘prevention’ and ‘treatment’.

## Examples of treatment:
* Run duplicate job(s) (for us, using Duplicate Check app) to identify and merge existing duplicates
* Delete Anonymous Households
* Where contacts have a salutation as a first name, move this to correct field
* Identified priority groups of records (e.g. councils) to manually enrich data from desktop research

## Examples of prevention:
* Set up duplicate monitoring to better understand causes of duplicates and for ongoing management
* Design a solution/process for archiving inactive contacts
* Build flows to update data (e.g. household address) when it is updated elsewhere (e.g. contact address)
* Identify all data collection methods and ensure key fields are included
* Resources needed: 1 day a week of Salesforce Admin, 3 days a week of data assistant. Time period: 6 months. Duplicate Check Premium.

## Resources:
### Tools
* Apsona dedupe 
* No Duplicates
* Data Loader
* Salesforce Insights
* Salesforce Import Wizard	
