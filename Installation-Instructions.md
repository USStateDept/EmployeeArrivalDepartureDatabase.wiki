**Purpose**

The purpose of this document is to provide an overview of the management database access rights, how to setup a new user at post and provide the location of associated files. *If you are not Shanghai, please modify the files, scripts, locations as appropriate with your post information.*


**Security**

Security groups are seeded into the MGTDB security groups in AD which give users access to a shared folder where the access database file is and associated SQL permissions.


**MGT Database Specific Security Groups (Create your Own)**

1.	SHG MGTDB LES: All LES who have access
2.	SHG MGTDB LES FMO: Voucher Examiner
3.	SHG MGTDB USDH: All USDH


**Shared Folders**

All of the shared folders for the MGT database are located here: 

       \\shanghaifp01\Public\My Data Sources. 
Folder permissions are: 
Share permissions are:

**Access Database by Role (script will create)**

1.	EAD_LES: for SHG MGTDB LES users
2.	EAD_LES_FMO: for SHG MGTDB FMO users
3.	EAD_USDH: for SHG MGTDB USDH users


**SQL Server**

Server Host: Shanghaiapx1<br>
User: Login using your ADM account<br>
Select SQL Server Management Studio – then load/run Shanghai_EAD_Script.sql<br>
Database: Shanghai_ArrDepart<br>
Table: dbo.EAD<br>
Data Connection: \\shanghaifp01\Public\My Data Sources\EAD_Data_Connection.dsn<br>


**Giving A User Access**

1.	Users should already be associated with a security group which is seeded into a MGTDB security group which gives them access to both the shared folder which the access file is in and associated SQL permissions. 
a.	If they are not able to gain access, make sure that the user is in a security group which is included in a MGT Database Specific Security Group based on users role (USDH or LES or LES FMO).
2.	Go to the shared folder and create a shortcut to the EAD.accdb to their desktop from Shanghai FP01 (DO NOT COPY THE ACCESS FILE – CREATE A SHORTCUT ON THEIR DESKTOP).
3.	Prior to opening the management database for the first time, open Access on their computer to allow for first time application initialization.

**Database Requirements Document**

You can find the requirements document listing all fields and database security group access rights here: 

          \\shanghaifp01\Public\My Data Sources\EAD_Requirements_Schema

**When setting up a user computer for the first time please take the following actions:**

**Hidden/Not Shown Fields**

You can see in the requirements spreadsheet that some fields are hidden based on role type. This is controlled not in SQL but in the Access front end (the fields are not included in the Access frontend so users can’t see them. These fields aren’t show due to PII/Department of State requirements/regulations and it is mandatory they aren’t available to the user groups noted.)
To hide the design view and form view to users ensure that the following options ARE NOT selected by going to: 

       /File/access options/current database 

1.	Display navigation pane
2.	Enable Layout View
3.	Enable design changes for tables in Datasheet view
4.	Allow Full Menus
5.	Allow Default Shortcut Menus

To allow users to export data the following must be enabled from:

           /File/access options/quick access toolbar/customize quick access toolbar/
1.	Save
2.	Undo
3.	Redo
4.	Export to Excel Spreadsheet
5.	Find
6.	Print Preview
7.	Quick Print

**Updates/Adding New Fields**
**Adding New Fields**

In order to add new fields you have to add them to the table in the SQL server and then insert them in Access. *You need to know what you are doing or you can cause problems*

My process for adding/updating is as follows:

1.	Copy  EAD.accdb into the staging folder
2.	Open accdb file while holding the SHIFT key (so all properties are visible)
3.	Make changes to EAD.accdb
4.	Test and make sure it works (without holding the SHIFT key)
5.	Replace the original EAD.accdb 
Users can then use the old links on their desktops to access the updated access database.
