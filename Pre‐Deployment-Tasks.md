**Introduction**
System Center Enterprise Dashboards solution is built on top of Power BI Reporting Services. Power BI Report Server is an on-premises report server with a web portal in which you display and manage reports and KPIs. Along with it come the tools to create Power BI reports, paginated reports, mobile reports, and KPIs. Your users can access those reports in different ways: viewing them in a web browser or mobile device, or as an email in their in-box.

**Download Power BI Reporting Server**
https://powerbi.microsoft.com/en-us/report-server/ 

Before you install Power BI Report Server
Hardware and software requirements
https://docs.microsoft.com/en-us/power-bi/report-server/system-requirements 
Licenses and Pricing
https://powerbi.microsoft.com/en-us/pricing/ 
Power BI Report Server is included with SQL Server Enterprise with Software Assurance.
https://community.powerbi.com/t5/Report-Server/Power-BI-Report-Server-pricing/td-p/257441 

**Power BI License**
you can find Power BI Report Server Activation Key at Volume Licensing as below screenshot.

![image](https://github.com/user-attachments/assets/40d2ba18-4e4f-4fe7-a3cc-bb24029a14a7)

**Install Power BI Report Server**
1- Browse to Power BI Report Server Download page
2- Download PowerBIReportServer.exe and PBIDesktopRS_Version.msi
![image](https://github.com/user-attachments/assets/161f9339-7c7b-40a8-b571-2e36dcdd584b)

3- Copy Power BI Report Server installation file to Report Server

4- On Welcome Page click on Install Power BI Report Server
![image](https://github.com/user-attachments/assets/fbcf4425-bc77-4284-8ee1-dda00a13016a)

5- Select Edition, insert Power BI Report Server Key and click Next
![image](https://github.com/user-attachments/assets/eda89041-869a-4780-bd32-6a91679b8fa0)

6- Accept License Terms and click Next
![image](https://github.com/user-attachments/assets/a89d7bd2-b6bf-415e-adf5-187d5c07d8ce)

7- On Install Database Engine Page, Click Next
![image](https://github.com/user-attachments/assets/2a67e478-9a43-4773-8cd2-1f9d7cddc677)

8- On Installation Path, Select Install Location and Click Install
![image](https://github.com/user-attachments/assets/ce7aca0e-2493-4069-a693-93b1e14248ac)

Configure Power BI Report Server
After Installation Completes, click on Configure report server. also, you can find this in start menu in case you want to do this task later.
![image](https://github.com/user-attachments/assets/50a6bb9e-b8c8-49f7-bc9f-5619ef3b492d)

This will open Report Server Configuration Manager

1- Select Server name and Report server instance then click Connect
![image](https://github.com/user-attachments/assets/e081cd9d-846b-42ea-b8af-c1a362a70612)

2- On report server status page, make sure report service status is started.
![image](https://github.com/user-attachments/assets/ec25739f-e4f1-4a4b-aa76-627f2e5bcc7b)
3- Click Service Account tab. Select required account to run Report Server service and click Apply
![image](https://github.com/user-attachments/assets/b4024f5c-0c81-44e6-9a5c-dac96eb68e15)

4- Select Web Service URL tab and Click Apply
![image](https://github.com/user-attachments/assets/9504ad5c-e0da-4857-9957-b9574907b4c1)

5- Select Database tab, Click on Change Database
![image](https://github.com/user-attachments/assets/3ef26496-5e59-4ffe-90aa-f1e379d4f31d)

6- on Change Database Windows, select Create a new report server database and click Next
![image](https://github.com/user-attachments/assets/fd06d6c4-6095-4bef-b264-857847e4146a)

7- Write SQL Server DB Engine that will host Report Server database. Click Test Connection and confirm Test Connection succeed then click Ok then Click Next
![image](https://github.com/user-attachments/assets/1b0a6bcc-37af-433e-8d20-78b5cfa9046d)
8- Enter Database name or keep default name then click Next
![image](https://github.com/user-attachments/assets/745d6052-8933-4619-bc4e-541bc218b1e8)
9- make sure credentials set properly to create required database and click Next
![image](https://github.com/user-attachments/assets/b3f5bf1a-32a7-46ae-8564-7214bb18af91)

10- in Summary Page, verify information and click Next
![image](https://github.com/user-attachments/assets/d7e4a31f-afda-458f-ba15-48d7c3744c58)

11- Make sure Database created successfully and click Finish
![image](https://github.com/user-attachments/assets/3b01bd2d-b490-49df-af13-37300b2702bb)

12- Select Web Portal URL page and Click Apply
![image](https://github.com/user-attachments/assets/6b45ff88-12ca-4b48-b080-9bcbb25e73dc)

13- Verify Web Portal URL deployment succeed and click on the URL
![image](https://github.com/user-attachments/assets/5abd39e9-5dc6-4057-8998-5f428ce0d29e)

14- Make sure Report Server URL is working fine.
![image](https://github.com/user-attachments/assets/af9c7a52-eda9-4fb6-85f8-e9f502f6c4f3)










