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

