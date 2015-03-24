**These are the requirements and steps for deploying current EUM system in a new country:**

1. Cloud space: Amazon Web Service(AWS) Instance
   * This is taken care of by the UNICEF Innovation Centre Team in Kampala during the pilot phase

2. Domain Name:"countryname.eums.uniceflabs.org"
   * This is taken care of by the UNICEF Innovation Centre Team in Kampala during the pilot phase

3. Dashboard, shape files, configuration with RapidPro, etc. 
   * A deployment guide is available here: https://github.com/unicefuganda/eums/wiki/Deployment-Guide
   * Deployment is done by the UNICEF Innovation Centre Team in Kampala during the pilot phase
   * UNICEF CO where EUMS will be deployed to have a RapidPro account with a connection either through an Android Relayer or SMS aggregator 

4. One time import of data from VISION for first setup
   * An overview of the VISION tables needed for the initial setup is provided below. More details can be found [here](https://docs.google.com/spreadsheets/d/1fIykHo0rR2KrsXc7jXj1w0EHBAxsano2D481VMR4FU4/edit#gid=0).

6. Daily/weekly import from VISION (Sales Orders, Purchase Orders and Release Orders) until the ITSSD completes the API with VISION
   * This is the responsibility of the UNICEF CO deploying EUMS

7. Technical support during the piloting of EUMS
   * This is taken care of by the UNICEF Innovation Centre Team in Kampala during the pilot phase  
 
  
--------------------------------------------  
  

**To deploy a new instance the following information is required from the Country Office:**  
1. **Shape files** reflecting the administrative boundaries of the country where EUMS will be deployed

2. **Sales Orders (ZORD)** – exported from VISION in Spreadsheet format   
Document Type : ZCOM, Budget Year (2015), Purchasing Group e.g. 617 for Uganda  
Daily/weekly import from VISION

3. **Purchase Orders (EXPD)** – exported from VISION in Spreadsheet format  
Purchasing Group e.g. 617 for Uganda, Pur Ord Doc Type : ZLC and ZOC, Pur Ord Document Date  
Daily/weekly import from VISION

4. **Release Orders (ZROSTS)** – exported from VISION in Spreadsheet format  
Plant e.g. 5617 for Uganda, Release Order Type e.g. ZLO and Release Order Date  
Daily/weekly import from VISION

5. **List of consignees (ZCSN)** - This has to be a CSV file which includes NAME, CUSTOMER_ID, and TYPE:  
NAME: Name of the consignee, as listed in Vision.
CUSTOMER ID: Customer id, which also comes from Vision.
TYPE: 'implementing partner' can be entered as a default for all rows.
e.g. 'John Smith', '22', 'implementing partner

6. **List of Programmes** - For Programmes, the CSV rows would include NAME and WB_ELEMENT_EX:  
NAME: Name of the programme, as it comes from Vision  
WBS_ELEMENT_EX: Also as is listed in Vision.

7. **List of System Users** - these are either UNICEF Officials or Implementing Partners that will be using EUMS  
System users can be added manually by the system administrator once EUMS is up and running

8. **List of Contacts** - these are sub-consignees or end users the system will interact with.  
The contacts can be added manually by system users once EUMS is up and running
