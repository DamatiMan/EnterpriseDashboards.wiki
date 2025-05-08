# Windows Server Core OS

Introduction
This guide will take you through the steps of deploying and configuring Enterprise Dashboards for Windows Servers

Getting Started
There are actions must be done before create and deploy System Center Enterprise Dashboard and steps you must take to properly deploy it.

Prerequisites
Before you start you must make sure you have the following prerequisites:

Power BI Reporting Service
Operations Manager 2012 R2, 2016 or 2019
Operations Manager Environment is healthy and does not suffer from performance issues.
Service Account to access databases
Windows Server Core OS Enterprise Dashboard Deployment
Use the following steps to deploy the Windows Servers Core OS Dashboards.

Step 1: Create Dashboard Group
Enterprise Dashboards scope is defined based on Operations Manager Group for each workload, for Windows Server Core OS Dashboard the scope group name is Windows Dashboard Group.

1. Open SCOM Console, browse to Authoring --> Groups

2. right Click on Groups and select Create a new Group

![image](https://github.com/user-attachments/assets/2c7bf7da-572c-493e-8fa0-f5a4bdf73b3b)

3. In Create Group Wizard, Type Group name "Windows Dashboard Group" and in Management Pack destination, click on New
![image](https://github.com/user-attachments/assets/d44709d6-d8ce-43c4-a565-b7f9b17b8c0d)

4. Create New management pack to save this group. click Next and in Knowledge Page click Create
![image](https://github.com/user-attachments/assets/95b9ec16-448f-44f5-b74a-faf5a5ad9d5d)

5. Verify Dashboard name and click Next
![image](https://github.com/user-attachments/assets/bff6e23d-8252-4b2e-83ec-48bfa6c99a9e)

6. On Explicit Members page, Click Next
![image](https://github.com/user-attachments/assets/56b18dd4-bafd-49c9-b044-9abe13b4ead0)

7. On Dynamic Members page, Click on Create/Edit rules
![image](https://github.com/user-attachments/assets/0330b4a1-6f11-4fb0-9c91-3f61cca38391)

8. Add Following Classes by selecting **class name** and then **Insert**
a. Windows Server + condition Is Virtual Node Does not equal 1
b. Windows Server Operating System
c. Logical Disk (Server)
d. Network Adapter (Server)
e. Health Service
Then Click **Ok**

![image](https://github.com/user-attachments/assets/4f523c89-c3ee-4a59-a4ee-0a9b7c7bd480)

9. Check Query formula written and click **Ok**
![image](https://github.com/user-attachments/assets/99831fda-556d-4fd7-9146-03b56fed4585)

10. Find the Group created, right click on it and select View Group Members
![image](https://github.com/user-attachments/assets/37a0d95c-4d96-44ea-b3b6-3af66ee53bd4)

11. Confirm Group members includes all objects that were mentioned in dynamic rules.
![image](https://github.com/user-attachments/assets/44360c05-c0a1-4da6-8d77-ce5b584b7a1a)




**Step 2: Modify Sync Rule
Enterprise Dashboards sync rule need to be modified to include new group created. the sync rule later, will start populating group members state information to EnterpriseDashbaord Database. follow below steps to add group to Sync Rule

Open SCOM Console, browse to Authoring Tab and select Management Pack Objects --> Rules
![image](https://github.com/user-attachments/assets/622db1c1-3db5-4a33-9bc6-a5d0a5eb7220)


Change Scope to be All Management Servers Resource Pool and then click Ok
![image](https://github.com/user-attachments/assets/ce423952-1a8e-44ee-88cc-6f5b50356449)

Right click on MSDashboards Unified Sync Engine for Multiple Groups and select Overrides --> Override the Rule --> For All objects of class: All Management Servers Resource Pool

![image](https://github.com/user-attachments/assets/eb34c711-6f19-4022-9a33-5bf8658bef40)


In Override Rule properties, Ensure the following overrides enabled:
a. Enabled = True
b. GroupList includes "Windows Dashboard Group"
c. SQLServer = <SQL Instance hosting EnterpriseDashboards Database>

![image](https://github.com/user-attachments/assets/1ad58b28-5a98-42c1-aa1b-8b8d2bc8ff43)

Click on Ok


**Step 3: Confirm Group populates information to EnterpriseDashboard Database**


Using SQL Management Studio, Open EnterpriseDashboard Database and expand Tables.
ensure WindowsDashbaordGroup table is created.
right click on the table and click on Select Top 1000 Rows. confirm results.

![image](https://github.com/user-attachments/assets/88074ad7-02eb-4fd6-bd43-30ee90df7dcc)

**Step 4: Import Dashboard Template File**
Following steps need to be applied on your desktop or Report server. make sure you have Power BI desktop installed (RS Version). you can download it from Power BI Report Server if you have required permissions.

![image](https://github.com/user-attachments/assets/1f1ee1a7-96de-43a2-b16e-31a677930966)

Download Windows Server Core OS Power BI Template

[Windows Servers Dashboard-5f954f9b-6076-453b-aeea-b75dcc59af4c.zip](https://github.com/user-attachments/files/20101399/Windows.Servers.Dashboard-5f954f9b-6076-453b-aeea-b75dcc59af4c.zip)

Open Template file

![image](https://github.com/user-attachments/assets/3b341960-c5db-4859-851d-924e959725a6)


Insert required parameters then click Load notes

![image](https://github.com/user-attachments/assets/fbc7bc34-3720-487b-8879-d5e9ef9b6c40)


Dashboard will start connecting to Operations Manager Databases and load required information to build visualizations

![image](https://github.com/user-attachments/assets/4571a9d6-02f1-404c-9e81-8847b8384dd9)


Finally, you will have the dashboard running

![image](https://github.com/user-attachments/assets/1591c8cd-fc62-47c4-8931-047e1d645b84)


***

**Step 5: Save Dashboard to Power BI Report Server**
Once the dashboard is ready to be published, follow below steps.

On Power BI Desktop, select File --> Save As --> Power BI Report Server

![image](https://github.com/user-attachments/assets/b5091612-b735-42b1-8391-efb9b0311be9)

Select or Type in Power BI Report Server Name and click Ok

![image](https://github.com/user-attachments/assets/01fa5d0b-a48d-4a67-bd15-ab94d01aee8a)

Open Power BI Report Server URL and Select published Dashboard

![image](https://github.com/user-attachments/assets/e2c906ac-5c2b-472b-bd95-c57b974b3588)



**Step 6: Configure Data Source Settings**

Data Sources does not have the real time information as it need to be configured after we published the dashboards. to do that, follow below steps:

On Power BI Report Server Web URL, Browse to Dashboard file location [DON'T OPEN IT].
On the file corner, click on "..." and select Manage

![image](https://github.com/user-attachments/assets/78b94a27-77b6-4225-8959-39c974ae9d46)

In Manage Tab, Select Data Sources
Type required credentials to connect to EnterpriseDashboards DB and click Test to verify connectivity

![image](https://github.com/user-attachments/assets/8a1eb508-e03d-4bd3-a6d4-3e21a19a601e)

scroll down and do the same for OperationsManagerDW Database.

![image](https://github.com/user-attachments/assets/950972e3-110f-457e-b6ad-806f73751eb5)

Confirm Test Connection is successful and click Save


***



***


***


# Active Directory Domain Services

Dashboard Group: AD Dashboard Group.

Add Following Classes by selecting class name and then Insert
a. Active Directory Domain
b. Active Directory Domain Controller Computer Role
c. Active Directory Service Component
d. Active Directory Topology Root

![image](https://github.com/user-attachments/assets/95106bc6-d908-4702-8f07-d21ea9788c14)


Download Active Directory Dashboard Power BI Template

[Active Directory Domain Services-ddaa0c5c-08e2-4872-95b7-7927eb2a5ec5.zip](https://github.com/user-attachments/files/20101493/Active.Directory.Domain.Services-ddaa0c5c-08e2-4872-95b7-7927eb2a5ec5.zip)


***
# Hyper-V Dashboard Deployment

Group name "HyperV Dashboard Group" 

Add Following Classes by selecting class name and then Insert
a. Server running Hyper-V
b. Hyper-V Virtual Hard Disk
c. Hyper-V Virtual Machine
Then Click Ok

![image](https://github.com/user-attachments/assets/25896e80-08b0-456b-90d1-3efaf9e28d68)

Download Hyper-V Dashboard Power BI Template

[Hyper-V Dashboard-6259a8a7-97d8-4ac2-b31e-d0a16df39042.zip](https://github.com/user-attachments/files/20101515/Hyper-V.Dashboard-6259a8a7-97d8-4ac2-b31e-d0a16df39042.zip)


***

# Operations Manager Health Dashboard

Group name "OpsMgr Dashboard Group"

Add Following Classes by selecting class name and then Insert
a. Data Warehouse Database
b. Operations Database
c. Operations Manager Management Group
d. Health Service Watcher
e. Management Server Agent
f. Microsoft Audit Collection Services Collector
g. Microsoft Audit Collection Services Forwarder

![image](https://github.com/user-attachments/assets/4ba1af86-a8fb-4a4d-b591-a4121a60d7a4)

Download Operations Manager Dashboard Power BI Template

[Operations Manager Dashboard-d24a842d-4170-4e1e-9fcb-fdb4a745460b.zip](https://github.com/user-attachments/files/20101547/Operations.Manager.Dashboard-d24a842d-4170-4e1e-9fcb-fdb4a745460b.zip)

***

# Microsoft SQL Server

Group name "SQL Dashboard Group" 


Add Following Classes by selecting class name and then Insert
a. MSSQL on Windows: DB Engine
b. MSSQL on Windows: Database
c. MSSQL on Windows: Agent
d. MSSQL on Windows: Agent Job
e. MSSQL on Windows: Local Discovery Seed
f. SQL Server Availability Group
g. Generic SQL Server Availability Replica
h. Generic SQL Server Database Replica

![image](https://github.com/user-attachments/assets/f502e945-45df-4979-a3cc-692fb5f9e578)


[SQL Server Dashboard-6da7d3a1-baed-4db5-8014-c7c46fede48b.zip](https://github.com/user-attachments/files/20101558/SQL.Server.Dashboard-6da7d3a1-baed-4db5-8014-c7c46fede48b.zip)



***

# Windows Cluster Services Dashboard

Group name "Cluster Dashboard Group" 

Add Following Classes by selecting class name and then Insert
a. Window Cluster
b. Monitoring Cluster Service
c. Cluster Disk
d. Cluster Network
e. Cluster Node
f. Cluster Resource Group
g. Cluster Shared Volume
h. Cluster Node Role


[Windows Cluster Services-b764fd55-aabe-43b0-9be1-48e4cab5b7b7.zip](https://github.com/user-attachments/files/20101573/Windows.Cluster.Services-b764fd55-aabe-43b0-9be1-48e4cab5b7b7.zip)


***

# MS Exchange Server

This Management Pack will add new rule in SCOM to collect Exchange Mail Flow (Mails Sent/Received). This is essential part of exchange dashboard. please download and import to SCOM below Management Pack

[EnterpriseDashboard.Exchange.Queue.Monitoring-47845391-5d96-4046-8b51-262da40724a8.zip](https://github.com/user-attachments/files/20101582/EnterpriseDashboard.Exchange.Queue.Monitoring-47845391-5d96-4046-8b51-262da40724a8.zip)

Group name "EX Dashboard Group"

Add Following Classes by selecting class name and then Insert
a. Exchange 2013 Customer Touch Point
b. Exchange 2013 Key Dependency
c. Exchange 2013 Organization
d. Exchange 2013 Server
e. Exchange 2013 Server Resource
f. Exchange 2013 Service Component
g. Exchange 2013 Service Perspective
h. Exchange 2013 Windows Service

![image](https://github.com/user-attachments/assets/28363cae-d95c-4d6a-9267-0ad91261ab2c)

[MS Exchange Dashboard-4cb49b93-f7cd-4dd9-9300-2198e19270b7.zip](https://github.com/user-attachments/files/20101591/MS.Exchange.Dashboard-4cb49b93-f7cd-4dd9-9300-2198e19270b7.zip)


***

# SharePoint Server Dashboard

Group name "SharePoint Dashboard Group" 

Add Following Classes by selecting class name and then Insert
a. SharePoint Farm
b. SharePoint Server
c. SharePoint Component
d. SharePoint Service
e. Base Class of Shared Service
f. SPHA Rule
g. WebApplication Service in SPService

[SharePoint Services Dashboard-07f2c9cd-dfe1-4d0b-b855-d00e5ff3f232.zip](https://github.com/user-attachments/files/20101597/SharePoint.Services.Dashboard-07f2c9cd-dfe1-4d0b-b855-d00e5ff3f232.zip)









