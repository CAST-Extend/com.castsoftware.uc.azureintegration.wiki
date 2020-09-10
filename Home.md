Welcome to the com.castsoftware.uc.azureintegration wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. <br/>Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of content
- [Introduction](#introduction)
- [Azure Tasks Overview](#overview)
- [AIP Console compatibility](#Console)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)   
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

## **Introduction**

Today, customers who use the Azure DevOps services do not have any way to integrate CAST AIP in their CI/CD. This is CAST’s attempt at providing them a solution to integrate AIP in their devops cycle.  

The Azure Integration extension comes with four Azure Build/Release tasks
* CAST AIP Console appCreation Task
* A combined task to perform CAST AIP Console Automation and Results Validation 
* CAST AIP Quality Gate Task
* CAST Bug Automation Tool
                                                                                                                                                      
These Azure tasks for CAST work with AIP Console API's, REST API's and Azure REST API's. 


<a name="overview"></a>
## Azure Tasks Overview
![img1](https://user-images.githubusercontent.com/29142794/91036601-42603080-e625-11ea-8a4d-ee766169adad.JPG)

![I2](https://user-images.githubusercontent.com/29142794/91036616-49873e80-e625-11ea-9069-90cf29f86f6b.JPG)

![I3](https://user-images.githubusercontent.com/29142794/91036624-4ee48900-e625-11ea-976f-d0641b89e5f4.JPG)

![I4](https://user-images.githubusercontent.com/29142794/91036638-53a93d00-e625-11ea-9bf0-b241b90b6445.JPG)

<a name="Console"></a>
## Compatibility with CAST Components
This extension is compatible with 
1. AIP Console 1.17.x and above, 
2. AIP 8.3.22, 
3. REST API that comes with Dashboard Packages 1.18 and above.    


<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the triplet):

| CAST AIP release       | CSS 2.0 or 3.0 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Download, Pre-Requisites, Installation and configuration instructions
**1. Extension Download**                                                                                                                           

  Follow the instructions available at
  https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension.

**2. Pre-Requisites**
* A build/release pipeline should be available on either Azure devops server/cloud
* Minimum .Net Framework version 4.0 should be installed on the server where Azure pipeline is available
* Recommended initial on-boarding using AIP Console only
* At least, one snapshot should have been run on the application for the task to run successfully
* The application’s Engineering Dashboard should be deployed either as a standalone application on a tomcat server or, as an integrated dashboard on the AIP Console
* The initial Action Plan should be created on the Engineering dashboard 
* Download com.castsoftware.aip.console.tools (minimum version 1.17.0-funcrel)  from  https://extendng.castsoftware.com.


* Create the logs folder (If not available) in the Root Folder where Bug Tracker Tool is installed.

**3. Installation of the Azure Tasks**

Once the extension is downloaded from ExtenNG, there will be a nupkg file. Unzip this file and there will be -

* A **.VSIX** file 
The .VSIX file should be installed either on the Azure Devops Collection for Azure Devops Server or in the organization of Azure Devops cloud.
Refer link on how to install an extension on Azure Devops

* B **castenv** folder from nupkg file and place it on azure devops server and path should be set as pipeline variable
* C  Place the downloaded com.castsoftware.aip.console.tools inside the **clijar** which is available inside **castenv** folder.
Place the castenv folder on the azure devops server and the path should be set as pipeline variable 

Once installed, the tasks need to be added to a Build/Release pipeline. Four tasks will appear when you search using "Cast".                                                      

## Adding the Tasks to Azure pipeline

![task1](https://user-images.githubusercontent.com/29142794/91033242-afbd9280-e620-11ea-91f6-a3a57ff14ef2.JPG)

Add the tasks into the Azure pipeline in the **same **order as specified below
* CAST AIP Console appCreation Task 

* CAST AIP Console Automation Task
* CAST AIP Quality Gate Task
* CAST Bug Automation Tool
 
**Important Note :** Though there is an additional appCreation task available to trigger application onBoarding through Azure pipelines, Cast recommends that the first onboarding should be done manually on AIP Console to get good congigurations

**4. Configuration**

**4.1 Setting up the Cast Environment Path**

**4.2 API Key Generation**

![ApiGenerate]( https://user-images.githubusercontent.com/29142794/91041280-5e67d000-e62d-11ea-97fb-6f408fbf0e37.JPG)

**4.3 Personal Access Token Generation**

* Create the Personal Access token with full permissions at the organisation level, Copy the token and use it while setting the Personal Access Token for the Bug Tracking task.
* refer link to create personal access token : https://docs.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=preview-page

**4.4 Custom Columns Creation in Azure Projects**

* Create the custom column "CastID" (Data Type : Number)in the Azure Devops Project
* Create the custom column "IsCASTAzurePosted" (Data Type : Boolean) in the Azure Devops Project.

For more details on how to create custom fields in Azure refer : https://devblogs.microsoft.com/devops/adding-a-custom-field-to-a-work-item/  

**4.5 Pipeline Variable Setup**

* After adding the tasks, all the below pipeline variables need to be created under the 'Variables' tab of the Azure pipelines

![Config2](https://user-images.githubusercontent.com/29142794/91033152-8bfa4c80-e620-11ea-9c89-c7644f077370.JPG)
 
**4.6 Configuration for CAST AIP Console appCreation Task**
![image](https://user-images.githubusercontent.com/29142794/91990060-e4cb9280-ed4e-11ea-8e68-9f1599defdd7.PNG)


**4.6.1** 

AIP Console App can be created with Using CAST AIP Console APP creation task, CAST AIP Console APP creation task required a following configurations.

          
     Configurations :
              App Name (Required ) : The name of the application to create on AIP console.
              Server URL (Optional) : AIP Console URL , default : localhost:8081
              Node Name (Required ) : specify the name of an AIP Node on which the application should be create. default : Automatically selected by AIP Console.

**4.7 Configuration for CAST AIP Console Automation Task**
![Rescan task](https://user-images.githubusercontent.com/29142794/91992351-aa172980-ed51-11ea-8a2f-4641c93fc720.png)
**4.7.1**

CAST AIP Console Automation Task can be used for automating the complete application re-scan process.This task can be included in CI-CD pipelines also ,which eliminates the manual process.Following are configurations are required.

          Application Name(Required)                     : Name of applications ,which has to be re-scan
          Version Name(Optional)                         : The name of the version to create. default: vYYMMDD.hhmmss, based on current date and time
          File/folder Path(Required)                     : The path to the source code archive (in ZIP or TAR.GZ format) to upload.
          Add Version (Default)                          : By default add version is selected ,it can be un-selected based based on the requirement.
          Only Deliver the source code(Optional)         : This option should be selected for only source code delivery required.
          Analysing the last delivered version(Optional) : This option should be selected for only analyzing the last delivered version of source code.
          Validating Analysis Result(Default)            : By default this option is selected ,with this option re-scanned result will be validated.
          Enable Security Dataflow(Optional)             : This option is used for enabling the application data security flow.
          Ignore analysis failures(Optional)             : By enabling this option ,any re-scan failures can be ignored.
          AIP Console Server URL(Optional)               : AIP Console URL , default : localhost:8081     
          Node Name (Required ) : specify the name of an AIP Node on which the application should be create. default : Automatically selected by AIP Console.

**4.8 Configuration for CAST AIP Quality Gate Task**

![image](https://user-images.githubusercontent.com/29142794/91534025-7c377c80-e92e-11ea-9f17-6f5efecc3d79.png)

**4.8.1 Quality Gate Task Input Variables to be set**

The task accepts two types of criteria inputs.

* Health Measure Scores

* Quality Metric Id's

Atleast one criteria needs to be set

**4.8.2 Setting the Gating Criteria**

**4.8.2.1. Health Measure**
   * One or more health measure scores of TQI/Robustness/Efficiency/Security/Changeability/Transferability, can be set as a gating criteria. 
   * To set a Health Measure as a criteria, enter a score between 1.00 and 4.00. If this value is set, the task will check if application's score on 
     the latest snapshot is greater than this set value. If not, the task will fail the application for the set criteria.

**4.8.2.2 Quality Metrics**
   * One or more Quality Metric Id’s can be set as a gating criteria.
   * To set quality metric id’s as a gating criteria, list all the metric id's against which you want to use as a gate in the metricId1, metricId2, metricId3 format. Ex.7126,7130,7156. 
The task will check if there are any violations for any of these metric id's on the latest snapshot and, fail the gate if even one metric id has number of violations > 0.
   * Getting the metric id’s 
Navigate through the Engineering Dashboard as below –
Home page -> Risk Model -> Total Quality Index -> All Rules and click the download link.
   ![Met2](https://user-images.githubusercontent.com/29142794/91033844-aa147c80-e621-11ea-8e2f-e1e66366ad27.JPG)

  * Open the downloaded excel and identify the Metric Id against the Metric Name/ Quality Rule to be set in the gating criteria. Get all the metric id’s needed.   
  ![Metricid](https://user-images.githubusercontent.com/29142794/91033893-bdbfe300-e621-11ea-8e47-c39c7bc8c6c5.JPG)

**4.9 Configuration for CAST AIP Bug Automation Task**
Enter the Values for following input boxes
* AZURE REST API URL
* Azure Organisation Name           
* Azure Project Name
* Personal Access Token (Value generated in the 3rd step of Pre-Requisites)

![Configure bug tool](https://user-images.githubusercontent.com/29142794/91810896-89c95c80-ebe3-11ea-98a8-df0bd1c53b69.JPG)


<a name="Operation"></a>
## Operation instructions

AIP Console appCreation Task

AIP Console Automation Task

Quality Gate Task

This task can be enabled or disabled in the azure pipeline at any point in time.

Bug Automation Task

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

