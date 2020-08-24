Welcome to the com.castsoftware.uc.azureintegration wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. <br/>Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of content
- [Introduction](#introduction)
- [AIP Console compatibility](#Console)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#TaskInfo)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect) 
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
* Latest Version of .Net Framework to be installed in the server
* Required at-least one re-scan
* At least, one snapshot should have been run on the application for the task to run successfully
* The application’s Engineering Dashboard should be deployed either as a standalone application in a tomcat server or, as an integrated dashboard on the AIP Console

## Create Custom Columns in Azure:
* Create the custom column "CastID" (Data Type : Number)in the Azure Devops Project
* Create the custom column "IsCASTAzurePosted" (Data Type : Boolean) in the Azure Devops Project for the above two steps refer : https://devblogs.microsoft.com/devops/adding-a-custom-field-to-a-work-item/  how to create custome fields in Azure

## Create Personal Access token in Azure: 
* Create the Personal Access token with full permissions at the organisation level, Copy the token and use it while setting the Personal Access Token for the Bug Tracking task.
* refer ling to create personal access token : https://docs.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=preview-page    

## Create Folder in Server :
* Create the logs folder (If not available) in the Root Folder where Bug Tracker Tool is installed.

## Post Installation steps:
Enter the Values for following input boxes
* AZURE REST API URL
* Azure Organisation Name           
* Azure Project Name
* Personal Access Token (Value generated in the 3rd step of Pre-Requisites)

## Configuration
* Azure Pipeline variables need to be set as per the image file.
 ![Config1](https://user-images.githubusercontent.com/29142794/91032910-3e7ddf80-e620-11ea-8610-882349a32365.JPG)

 ![Config2](https://user-images.githubusercontent.com/29142794/91033152-8bfa4c80-e620-11ea-9c89-c7644f077370.JPG)

## Task Level configuration
* ![task1](https://user-images.githubusercontent.com/29142794/91033242-afbd9280-e620-11ea-91f6-a3a57ff14ef2.JPG)
* Task configuration order
  ![Task2](https://user-images.githubusercontent.com/29142794/91033748-85b8a000-e621-11ea-931f-684294c70ac2.JPG)

  ![task](https://user-images.githubusercontent.com/29142794/91036056-43dd2900-e624-11ea-8ca2-341e02848ae5.JPG)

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
   ![Met2](https://user-images.githubusercontent.com/29142794/91033844-aa147c80-e621-11ea-8e2f-e1e66366ad27.JPG)

  * Open the downloaded excel and identify the Metric Id against the Metric Name/ Quality Rule to be set in the gating criteria. Get all the metric id’s needed.   
  ![Metricid](https://user-images.githubusercontent.com/29142794/91033893-bdbfe300-e621-11ea-8e47-c39c7bc8c6c5.JPG)

<a name="Operation"></a>
## Operation instructions
This extension requires a following steps -
* Need to unzip the nupkg file.
* Uplaod the vsix file as per the below url on both cloud an azure devops server Microsoft url azure
* Unzip the castenv folder from nupkg file and place it on azure devops server and path should be set as pipeline variable

* Pipeline and task level variable should also be set as per configuration section. 


<a name="TaskInfo"></a>
### Azure task information
![img1](https://user-images.githubusercontent.com/29142794/91036601-42603080-e625-11ea-8a4d-ee766169adad.JPG)

![I2](https://user-images.githubusercontent.com/29142794/91036616-49873e80-e625-11ea-9069-90cf29f86f6b.JPG)

![I3](https://user-images.githubusercontent.com/29142794/91036624-4ee48900-e625-11ea-976f-d0641b89e5f4.JPG)

![I4](https://user-images.githubusercontent.com/29142794/91036638-53a93d00-e625-11ea-9bf0-b241b90b6445.JPG)

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in AIP Console -> Details Page under reports section or "Execute" tab of CMS in "Reports and Logs" section with a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?

This extension executes queries against the three schemas used to analyze an application. It delivers the results in an Excel document.<br/>
The ResultsSummary tab provides the following information:


* The application name;

* The list of the checks done;
* The global status of the analysis validation.
** The following information is available for each check:

* A short description of the check (audit checks);
* The conditions to be fulfilled to pass the check (Threshold);


The report provides the following check information:

* Dead Code delta for latest 2 snapshots (in %): Provides the delta (in percentage) of dead code between two latest snapshots. The check  passes if delta is less than 5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 15%, and red if it is equal to or greater than 15%.
* TQI Variation (in %): Provides the variation (in percentage) of TQI (Total Quality Index) between two latest snapshots. The check  passes if delta is in between +-5% else  it fails. The global status is green if this value is less than 5%, amber if it is equal to or greater than 5% and lower than 10%, and red if it is equal to or greater than 10%.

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

