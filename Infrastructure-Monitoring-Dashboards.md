**Introduction**
IT infrastructure monitoring is complex and can involve hundreds to thousands of devices. Physical, virtual and a wide variety of applications and services. To keep on top of everything IT Administrator needs a monitoring solution that can see the complete picture and bring detailed systems information in a simple and fully integrated solution.
With System Center Enterprise Dashboard, you can visualize all components monitored in System Center Operations Manager (SCOM) to create very comprehensive and integrated dashboard solution with a simple, all included features to make it easy to monitor practically anything a system admin may encounter.

**System Center Operations Manager Dashboard**
![image](https://github.com/user-attachments/assets/46f5e95d-a51f-4b25-b98b-53080cbf84e8)

**Windows Server Core OS Dashboard**
![image](https://github.com/user-attachments/assets/0beff795-e506-4217-88e9-2639d4872a36)

**Active Directory Domain Services**
![image](https://github.com/user-attachments/assets/c8916ed6-4630-42a6-92af-1a93d892e1fa)

**SQL Server DB Engine**
![image](https://github.com/user-attachments/assets/d1f92c2a-b083-4b1f-8cf8-d052f4c72385)

# Create EnterpriseDashboards Database
How to implement the Enterprise Dashboards Database
Run the database creation script also mentioned below. The script will help in deploying the database in an automated way.
`# Copyright (c) 2020 Microsoft Corporation. All rights reserved.`
`# THIS CODE IS MADE AVAILABLE AS IS, WITHOUT WARRANTY OF ANY KIND. THE ENTIRE RISK`
`# OF THE USE OR THE RESULTS FROM THE USE OF THIS CODE REMAINS WITH THE USER.`
`#Import SQL Server Module called SQLPS`
`Import-Module SQLPS -DisableNameChecking`
`#Your SQL Server Instance Name. If default leave it blank`
`#enumerate sql instances`
`$instances=(Get-WmiObject -ComputerName "localhost" win32_service | where {$_.name -like "MSSQLSERVER*"}).name`
`Write-host "The instances you have on the server are = $instances"`
`$Inst = read-host 'Please enter the instance name, for default instance just enter to continiue' `
`#foreach ($i in $instances){`
`#if ($inst -ne $i -or $Inst -ne $null) {write-host "no valid instance" $null}`
`#}`
`try{`
`$Srvr = New-Object -TypeName Microsoft.SqlServer.Management.Smo.Server -ArgumentList $Inst`
`$dbs=$srvr.databases.name`
`$DBName = "EnterpriseDashboards"`
`if($dbs -eq $DBName ) {  write-host "The database $DBName already exists!!!" -foregroundcolor "red" ;exit }`
`Else {$db = New-Object -TypeName Microsoft.SqlServer.Management.Smo.Database($Srvr, $DBName);`
      `$db.Create();`
      `$db.RecoveryModel = [Microsoft.SqlServer.Management.Smo.RecoveryModel]::Simple;`
       `$db.Alter();`
      `write-host "The $DBName database is succesfully created!!!" -foregroundcolor "magenta"`
      `$dbname.size}`
`#Confirm, list databases in your current instance`
`$Srvr.Databases |Select Name, recoverymodel,owner, CreateDate,size|ft -auto`
`}`
`catch {write-host "This Instance doesn't exists!!!" -foregroundcolor "cyan"}`

**Confirm Database created successfully in SQL DB Engine.**
![image](https://github.com/user-attachments/assets/d49abf5d-dfa8-456a-9fc3-cbbf75bfb47e)

**Configure Database Users**
Make sure required Service Account have DB Owner Access to this Database.


# Enterprise Dashboards Management Pack
Introduction
This guide will take you through the steps of deploying and configuring Enterprise Dashboard Management Pack.

Getting Started
This management pack needed for the Sync Engine which populates the health state of the objects in Enterprise Dashboards.

**Enterprise Dashboards MP**
This management pack has one Rule named "MSDashboards Unified Sync Engine for Multiple Groups" targeted to All Management Server Resource Pool. This rule is configured to accept list of SCOM Groups and query health state information for all group members. This information will be later synced to an external database "EnterpriseDashboards" in a readable format.

The rule i disabled by default. Engineers need to create an override to enable and specify Groups which will be used in Infrastructure Dashboards.

**Note:**
You should follow the exact naming convention for Dashboard Group names as these groups are translated into SQL Tables and table names are hard coded in all Dashboard files! To avoid typing errors you can use the following PowerShell command to get the list of groups
$grp='';Get-SCOMGroup |where {$_.Displayname -match ' Dashboard Group$'}|?{$grp+=$_.Displayname+";"};$grp.Substring(0,$grp.Length-1)
Sample output, your results might be different depending on the implementation
AD Dashboard Group;Windows Dashboard Group;Ex Dashboard Group;SQL Dashboard Group

**Import EnterpriseDashboard.mp Management Pack**

follow below steps to import Enterprise Dashboard Management Pack and look which rule
1- Download Management Pack file:
[EnterpriseDashboard-e2bec151-8582-4e2b-a11b-4f5312eadf65.zip](https://github.com/user-attachments/files/20101240/EnterpriseDashboard-e2bec151-8582-4e2b-a11b-4f5312eadf65.zip)
2- Open SCOM Console --> Administration tab and then browse to Management Packs --> Installed Management Packs
![image](https://github.com/user-attachments/assets/f01986c2-1bcd-44b9-bb22-b53b57511a83)
3- Right click on Management Packs and click on Import Management Packs
![image](https://github.com/user-attachments/assets/d05af774-e148-4d5b-8ee9-19f9502fee32)
4- Click on Add and select Add from Disk
![image](https://github.com/user-attachments/assets/4405d0ca-5676-4d15-9a1e-e14580b32b51)
5-On Online Catalog Connection warning click No
![image](https://github.com/user-attachments/assets/276b1dd1-6d9d-4490-9ebc-dcb37967fd74)
6-Locate EnterpriseDashboard.mp file and click Open
![image](https://github.com/user-attachments/assets/7128a2c5-3d71-4c23-b307-4ed7b8177a81)
7- Click on Install to import management pack
![image](https://github.com/user-attachments/assets/d7638656-bffb-4932-8028-430acf3f5926)



**Review and Enable MP Sync Rule**


Review the Sync rule, follow below steps:
1- Open SCOM Console --> Authoring tab and click on Management Packs
![image](https://github.com/user-attachments/assets/d82171eb-657b-4fcd-9c19-9755b55eda95)

2- In Rules page, Click on Change Scope, click on View all targets and type all management servers resource pool, Select all targets and then click Ok
![image](https://github.com/user-attachments/assets/b1fd1589-e1f3-448a-b3e5-acf53b966f64)

3- check MSDashboards Unified Sync Engine for Multiple Groups rule. its disabled by default
![image](https://github.com/user-attachments/assets/f2e7496f-d552-4fc1-a33d-cc61d3b16686)


4- Right click on the rule, select Overrides --> Override the Rule --> For all objects of class: All Management Servers Resource Pool
![image](https://github.com/user-attachments/assets/40abc3b4-ed8d-431c-bfb8-a4486ba6d7a7)

5- In Rule Override properties, change below properties:
a) Enabled --> Override value = True
b) SQLServer --> Override value = <SQLServer Hosting EnterpriseDashbaords Database>
![image](https://github.com/user-attachments/assets/7df68c4d-ea18-460c-95d5-e105ad3002fd)

6- In Management Pack section, Click on New and Type new management pack name then click Next
![image](https://github.com/user-attachments/assets/597cbbfd-6112-41e1-a1e9-3686f29ed964)
7- On Knowledge page, click on Create
8- Back to Override Page, Confirm Management pack name and click on Ok


