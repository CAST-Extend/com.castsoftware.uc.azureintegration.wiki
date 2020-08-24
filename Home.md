Welcome to the com.castsoftware.uc.azureintegration wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. <br/>Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of content
- [Introduction](#introduction)
- [AIP Console compatibility](#Console)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use BAT script](#Bat) 
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

## **Introduction**

Today, customers who use the Azure DevOps services do not have any way to integrate CAST AIP in their CI/CD. This is CAST’s attempt at providing them a solution to integrate AIP in their devops cycle.  

<a name="Console"></a>
## AIP Console compatibility
This extension has been tested with AIP Console 1.17.x and above, and AIP 8.3.22 and above.    


<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the triplet):

| CAST AIP release       | CSS 2.0 or 3.0 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Download, Installation and Pre-Requisites/configuration instructions
Follow the instructions available at
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension.
## Pre-Requisites
* Required Azure devops server and cloud
* Minimum of AIP core version 8.3.22
* Minimum of AIP Console  version 1.17
* Required at-least one re-scan
* At least, one snapshot should have been run on the application for the task to run successfully
* The application’s Engineering Dashboard should be deployed either as a standalone application in a tomcat server or, as an integrated dashboard on the AIP Console

## Configuration
* Azure Pipeline variables need to be set as per the image file.
* https://user-images.githubusercontent.com/29142794/91032910-3e7ddf80-e620-11ea-8610-882349a32365.JPG
* https://user-images.githubusercontent.com/29142794/91033152-8bfa4c80-e620-11ea-9c89-c7644f077370.JPG

## Task Level configuration
* https://user-images.githubusercontent.com/29142794/91033242-afbd9280-e620-11ea-91f6-a3a57ff14ef2.JPG
* Task configuration order
 - https://user-images.githubusercontent.com/29142794/91033748-85b8a000-e621-11ea-931f-684294c70ac2.JPG

## Setting the Gating Criteria
1. Health Measure 
   * One or more health measure scores of TQI/Robustness/Efficiency/Security/Changeability/Transferability, can be set as a gating criteria. 
   * To set a Health Measure as a criteria, enter a score between 1.00 and 4.00. If this value is set, the task will check if application's score on the latest snapshot is greater than this set value. If not, the task will fail the application for the set criteria.
2. Quality Metrics
  * One or more Quality Metric Id’s can be set as a gating criteria.
  * To set quality metric id’s as a gating criteria, list all the metric id's against which you want to use as a gate in the metricId1, metricId2, metricId3 format. Ex.7126,7130,7156. 
The task will check if there are any violations for any of these metric id's on the latest snapshot and, fail the gate if even one metric id has number of violations > 0.
  * Getting the metric id’s 
Navigate through the Engineering Dashboard as below –
Home page -> Risk Model -> Total Quality Index -> All Rules and click the download link.
   - https://user-images.githubusercontent.com/29142794/91033844-aa147c80-e621-11ea-8e2f-e1e66366ad27.JPG

  * Open the downloaded excel and identify the Metric Id against the Metric Name/ Quality Rule to be set in the gating criteria. Get all the metric id’s needed. 

  - https://user-images.githubusercontent.com/29142794/91033893-bdbfe300-e621-11ea-8e47-c39c7bc8c6c5.JPG

<a name="Operation"></a>
## Operation instructions
This extension requires a license key allowing the function points counting to be entered and registered in the CAST Analysis and Dashboard services.  

Configuration is possible thanks to `config.properties` file is also available in the same folder which contains the threshold value for calculating the AEFP/AETP ratio. Please do not delete this it will impact or raise an error during snapshot.

<a name="Analysis"></a>
### Analysis processing
The analysis automatically executes the extension after the snapshot generation (after_snapshot extension point).

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in AIP Console -> Details Page under reports section or "Execute" tab of CMS in "Reports and Logs" section with a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?

This extension executes queries against the three schemas used to analyze an application. It delivers the results in an Excel document.<br/>
The ResultsSummary tab provides the following information:


* The application name;
* The snapshot name;
* The snapshot Date;
* The list of the checks done;
* The global status of the analysis validation.
** The following information is available for each check:

* A short description of the check (audit checks);
* The conditions to be fulfilled to pass the check (Threshold);
* The conditions to be fulfilled to have a global status green, amber or red (Overall threshold);
* The values checked (Check value);
* The status of the check: passed or failed (Check status);
* An optional link to the tab containing detailed information (Detail report);
* Hints on how to interpret the results and on actions to take (AIA Interpretations/Actions).

The report provides the following check information:

* Dead Code delta for latest 2 snapshots (in %): Provides the delta (in percentage) of dead code between two latest snapshots. The check  passes if delta is less than 5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 15%, and red if it is equal to or greater than 15%.
* TQI Variation (in %): Provides the variation (in percentage) of TQI (Total Quality Index) between two latest snapshots. The check  passes if delta is in between +-5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 10%, and red if it is equal to or greater than 10%.
* Transferability (in %): Provides the variation (in percentage) of Transferability Health Factor between two latest snapshots. The check  passes if delta is in between +-5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 15%, and red if it is equal to or greater than 15%.
* Efficiency (in %): Provides the variation (in percentage) of Efficiency Health Factor between two latest snapshots. The check  passes if delta is in between +-5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 10%, and red if it is equal to or greater than 10%.
* Security (in %): Provides the variation (in percentage) of Security Health Factor between two latest snapshots. The check  passes if delta is in between +-5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 10%, and red if it is equal to or greater than 10%.
* Changeability (in %): Provides the variation (in percentage) of Changeability Health Factor between two latest snapshots. The check  passes if delta is in between +-5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 15%, and red if it is equal to or greater than 15%.
* Robustness (in %): Provides the variation (in percentage) of Robustness Health Factor between two latest snapshots. The check  passes if delta is in between +-5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 15%, and red if it is equal to or greater than 15%.
* Critical Violation Variation (in %): Provides the variation (in percentage) of Critical Violations between two latest snapshots. The check  passes if delta is in between +-5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 10%, and red if it is equal to or greater than 10%.
* Code Lines Variation (in %): Provides the variation (in percentage) of Code Lines between two latest snapshots. The check  passes if delta is in between +-5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 10%, and red if it is equal to or greater than 10%.
* Validation of Technology Wise LOC: Provides the variation in LOC - Technology wise between 2 snapshots. This check  passes if variation is in between 0-30% or less than -20% else  it fails. The global status is green if this value is between 0 and 30% or less than -20%, and red in other cases.
* Validation of database server name change: Provides the indicator if there is a change in the database server name between two versions of analysis. This check  passes if  there is no change in database server name else  it fails. The global status is green if there is no change in database server name, and red in the other cases.
* Validation of Added or Removed Technology: Provides the information if any technology is newly added or removed in latest version. This check  passes if no new technology is either added or old technology is removed else  it fails. The global status is green if no new technology is added and no old technology is removed, and red in the other cases.
* Excluded objects evolution: Provides the variation (in percentage) for Excluded objects between 2 latest snapshots. This check  passes if the variation is less than 5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 10%, and red if it is equal to or greater than 10%.
* Validation of added & deleted objects: Provides information about the variation (in percentage) for added or deleted objects between two latest snapshots. This check  passes if the variation is less than or equal to 15% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 15%, and red if it is equal to or greater than 15%.
* Validation of diagnostic stability: Provides information about the variation in violations between two latest snapshots. This check  passes if there is a variation of +-20% else  it fails. The global status is green if this value is less than 20%, and red in the other cases.
* Excluded object in common objects: This check provides the information about the excluded objects which were common (added/deleted) earlier but in the latest snapshot are coming excluded. This check  passes if there is no such excluded objects else  it fails. The global status is green if there is no such excluded object, and red in the other cases.
* TWRI Check: Provides the variation (in percentage) in TWRI between snapshots. This check  passes if transactions in  the current version are equal or more than in the previous version else  it fails. The global status is green if transactions in the current version are equal or more than in the previous version, and red in the other cases.
* Added and Lost Metrics check: Provides the variation (in percentage) in number of Added/Lost metrics (violations) between two snapshots. This check  passes if there  is no added/lost metrics between the two latest snapshots else  it fails. The global status is green if there is no added or lost metrics, amber if there is less than 10 added or lost metrics, and red if there are 10 or more added/lost metrics.
* Validation of analysis vs dashboard: Provides information about the variation of the number of objects  in the analysis and the snapshot. This check  passes is if the variation is in between 0 to 5% i.e. less that 5% objects are not in synch between analysis and snapshot else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 15%, and red if it is equal to or greater than 15%.
* AEFP/AETP ratio: Provides the AEFP vs AETP Ratio. This ratio determines application’s functionality vs the technical aspects. This check  passes if the AEFP/AETP ratio is greater than 70% else  it fails. The global status is green if this value is equal to or greater than 70%, amber if it is greater than 50% and less than 70%, and red if it is less than 50%.
* Large SCC Group check: Provides the list of objects that form the Large SCC group. This check  passes if there is no such group else  it fails. The global status is green if there is no such group, and red  in the other cases.
* Artifact Coverage: Provides the percentage coverage of artifacts  that are part of transactions. This check  passes if more than 30% of artifacts are part of a transaction else  it fails. The global status is green if this value is equal to or greater than 50%, amber if it is greater than 30% and lower than 50%, and red if it is equal to or lower than 30%.
* Empty Txn Ratio: Provides the ratio of Empty vs non – empty transactions. This check  passes if less than 10% of the transactions are empty else  it fails. The global status is green if this value is less than 10%, amber if it is equal to or greater than 10% and lower than 30%, and red if it is equal to or greater than 30%.
* TFP to DFP Ratio: Provides the ratio between Transaction Function Points vs Data Function Points. This check  passes if the TFP to DFP ratio is between 2%  and 4% else  it fails. The global status is green if this value is equal to or greater than 2% and lower than 4%, amber if this value is equal to or greater than 1% and lower than 2% or equal to or greater than 4% and lower than 5%, and red in the other cases.
* AEFP Transaction moved to AETP: Provides the data about the objects which were involved in functionality (Function Points) earlier but are now moved to technical points. This check  passes if no such objects  is found else  it fails. The global status is green if this value is lequal to or lower than 0%, amber if it is greater than 0% and equal to or lower than 20%, and red if it is  greater than 20%.
 

<a name="Bat"></a>
## How to use the BAT script
A script is available to execute the extension independently of the analysis and the snapshot generation. It is available with the extension. It is located in the folder where the extension is installed.

Before using the script:
Points to check before using BAT script.
1. Open onboarding.bat in an editor;
2. Adapt the variable values and the path to your environment;. 
3. Save your changes.

Note that there is also a file names config.properties. It defines the threshold value for checking the AEFP/AETP ratio. You should not delete this file.

<a name="KnownIssues"></a>
## Known issues
- None

<a name="Limitations"></a>
## Limitations and potential enhancements
- None

<a name="RN"></a>
##  Release Notes
#### Version 1.0.0
- Initial publication
#### Version 1.0.1
- Updated validation checks
#### Version 1.0.2
- Modified Empty Trnx validation checks

#### Version 1.0.3
- Modified validation checks and added the disable mailing functionality 


#### Version 1.0.4
- Added below validation checks also and removed the details report for the check Artifact Coverage due to consuming more time.
* Technology wise LOC - No Change 
* Validation of new Dynamic Links
* Number of pending alerts in DMT 
* Artifacts Coverage Variation %
* Empty Transaction Variation %
* Technologies not interacting with others (Orphan Technologies)


#### Version 1.0.5
- Removed the Delta Data function check
* Added Artifact Coverage checks detail report again

#### Version 1.0.6
- Fixed some issue related to checks and performance also
* Added 3 features related to report
* Need to set the parameter inside the config.property file to use below features
   1. Checks and Details report (ChkFlag=Y) This is default
   2. Only Check report (ChkFlag= and rptFlag=)
   3. Only detail report (rptFlag=Y)
