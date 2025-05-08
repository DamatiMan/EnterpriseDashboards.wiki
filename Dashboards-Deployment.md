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
