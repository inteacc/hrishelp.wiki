
# 1 - Workflow
## 1.1 Create the workflow profile for the screen


## 1.2 Configure workflow


## 1.3 Background job
You can schedule a background job to run a program to update the approval status of different documents e.g. When the workflow is fully approved/declined, the approval status of the original document e.g. Leave application, hiring request etc. to be updated automatically.

In order to automatically update the approval status, you have two alternative options:
1) Quartz job in Inteacc
2) Schedule job in the database

### 1.3.1. Schedule the job in the database

#### SQL SERVER
To run a stored procedure in SQL Server at regular intervals, you can use SQL Server Agent to create a SQL Server Agent Job. Here are the steps to create a job that runs your stored procedure every 5 minutes:

a) Create a SQL Server Agent Job:

Open SQL Server Management Studio (SSMS).
Connect to your SQL Server instance.
Expand the "SQL Server Agent" node in Object Explorer.
Right-click on "Jobs" and choose "New Job..."

b) Configure the Job:

Provide a meaningful name for the job in the "Name" field.

In the "Steps" section, click "New" to add a new job step.

In the "General" tab of the New Job Step dialog:

c) Enter a name for the step.
Choose "Transact-SQL Script (T-SQL)" as the type.
Enter the T-SQL code to execute your stored procedure, for example:
sql
Copy code
`EXEC spWF_UpdateOriginalDocStatus;`

In the "Advanced" tab, you can set the "On success action" and "On failure action" according to your requirements.

Click "OK" to save the job step.

d) Schedule the Job:

In the "Schedules" section of the "New Job" dialog, click "New" to create a new schedule.
In the "New Job Schedule" dialog:
Enter a name for the schedule.
Choose "Occurs every" and set the frequency to "5" minutes.
Click "OK" to save the schedule.
Review and Save:

Review the configuration of your job.
Click "OK" to save the job.
Now, the SQL Server Agent Job is configured to run your stored procedure every 5 minutes. It's important to ensure that SQL Server Agent is running.

Note: The ability to create SQL Server Agent Jobs may require appropriate permissions. If you encounter any issues, check your permissions or consult with your database administrator.

## Stored procedure - to update the main document approval status after workflow completion

```sql
-- ================================================
-- Template generated from Template Explorer using:
-- Create Procedure (New Menu).SQL
--
-- Use the Specify Values for Template Parameters
-- command (Ctrl-Shift-M) to fill in the parameter
-- values below.
--
-- This block of comments will not be included in
-- the definition of the procedure.
-- ================================================
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
-- =============================================
-- Author:      <Author,,Name>
-- Create date: <Create Date,,>
-- Description: <Description,,>
-- =============================================
ALTER PROCEDURE spWF_UpdateOriginalDocStatus 
    -- Add the parameters for the stored procedure here

AS
BEGIN
    -- SET NOCOUNT ON added to prevent extra result sets from
    -- interfering with SELECT statements.
    SET NOCOUNT ON;

    DECLARE @TableName NVARCHAR(255)
    DECLARE @EntityIdColumn NVARCHAR(255)
    DECLARE @IdColumn NVARCHAR(255)
    DECLARE @UpdateQuery NVARCHAR(MAX)

    DECLARE @CursorStatus INT;
    DECLARE @WorkflowStatus INT

    DECLARE UpdateCursor CURSOR LOCAL FAST_FORWARD FOR 
        SELECT DISTINCT TABLE_NAME, ENTITY_ID, ID, WORKFLOW_STATUS FROM [dbo].[MDG_WF_MAIN_DOC_UPDATE]

    OPEN UpdateCursor

    FETCH NEXT FROM UpdateCursor INTO @TableName, @EntityIdColumn, @IdColumn, @WorkflowStatus

    WHILE @@FETCH_STATUS = 0
    BEGIN
        SET @UpdateQuery = 'UPDATE ' + QUOTENAME(@TableName) + ' SET [PROCESS_STATE] = CASE WHEN ' + CAST(@WorkflowStatus AS NVARCHAR(10)) + ' = 30 THEN 60 WHEN ' + CAST(@WorkflowStatus AS NVARCHAR(10)) + ' = 60 THEN 30 ELSE [PROCESS_STATE] END WHERE [ID] = ''' + REPLACE(@EntityIdColumn, '''', '''''') + ''';'

        EXEC sp_executesql @UpdateQuery

        UPDATE [dbo].[MDG_WF_MAIN_DOC_UPDATE] SET ORIGINAL_DOC_UPDATED = 1, ORIGINAL_DOC_UPDATE_DATE = CURRENT_TIMESTAMP WHERE ID = @IdColumn

        FETCH NEXT FROM UpdateCursor INTO @TableName, @EntityIdColumn, @IdColumn, @WorkflowStatus
    END

END
GO

```

# 2 - Security and user access management

## 2.1 User roles

User roles and business user roles are defined by the system administrator of the Inteacc HCM application. 

There are two types of roles you can create -
1) Resource roles
2) Row-level roles

The resource roles may contain one or more child resource roles. This is done mainly in two steps depending on how many hierarchies you choose to build on the user access management since a child resource role may contain children resource roles.

* Resource role: This is created for individual transactions with full or sub-section of access privilege.
* Resource role with children resource roles: One or more user roles can be used to create such roles.

Roles and users
<img width="988" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/6e28595a-a94d-413a-8cd3-8ca21686c23f">


The resource roles name is a text field, therefore the system will accept any type of name you may consider. However, in order to organize it properly, we would recommend the following coding principle:


| Segment Seq.| Digits | Name                | Description                                                |
|-------------|--------|---------------------|------------------------------------------------------------|
| 1           | 2      | Application module  | Enter the module code in 2 digits                          |
| 2           | 2      | Role code           | 2 digits main role code. Use "-" between segments 1 and 2   |
| 3           | 1      | CRUD privilage.     | CRUD action indicator in 1 digit                           |


Example

<img width="1066" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/8e65a0ac-4d32-4a2d-b019-c2eec112b288">


### 1. Segment 1: Application module codes

| Module code  | Module name                                         |
|--------------|-----------------------------------------------------|
| 01           | Master data General                                 |
| 02           | Organization and compensation management            |
| 03           | Hiring management                                   |
| 04           | Talents and succession planning                     |
| 05           | Performance management                              |
| 07           | Leave and attendance                                |
| 08           | Payroll                                             |
| 09           | Loan management                                     |
| 08           | Income tax                                          |
| 09           | Employee fund                                       |


### 2. Segment 2 - Role code

Role codes will have 3 different categories for which the serial starts as defined below:


Start with 001 and increment by 1

| Category name   | Sequence                                                                                         |
|-----------------|-------------------------------------------------------------------------------------------------|
| Master data     | Start with 11. <br/> Each role code will have 0 for all CRUD and part of CRUD as defined in section 3 below |
| Transactions    | Start with 41
| Business roles or parent role | 91        |                                                                           |

Role creation recorded training session.

https://us06web.zoom.us/rec/share/D1TQx_XlPYAdG5cqC6sPY88Xvd0p3_MENZsUWAbcIdn395SbEaohDcQJxyitiG01.7DnvxXzfXIipUrkm


### 3. Segment 3 - CRUD privilage

| Value | Meaning                                                                                         |
|-------|-------------------------------------------------------------------------------------------------|
| 0     | When the role is defined with all the access privileges i.e. CRUD - Create, Read, Update, Delete. |
| 1     | Create privilege only                                                                           |
| 2     | Read only                                                                                       |
| 3     | Update only                                                                                     |
| 4     | Delete only                                                                                     |
| 5     | Create, Read, Update (no delete)                                                                |
| 6     | Read entity and attributes only (no menu access)                                                |

## 2.2 Row level role

Row-level roles allow you to restrict access to particular rows of data, in other words to entity instances.



# 3 - Configuration and master data

## 3.1 Master data: create 
Create the master data according to the following sequence

### General master data
1. Business Industries
1. Continents
1. Currency
1. Country and provinces
1. Holiday
1. Holiday Calendar
1. Punctual attend criteria
1. OT rounding rules
1. Workshift
1. Workshift rotate rules
1. Operating location
1. Unit of measure
1. Religion
1. District
1. Hierarchy Group
1. Hierarchies
1. Company


### Accounts
1. Account Group
1. Account
1. Bank Category
1. Bank
1. Bank branch
1. Bank account
1. Cash account
1. Cost centre category
1. Cost centre group
1. Cost centre
1. Financial year

### Tax
1. Tax authority
1. Tax profile


### Organization
1. Job family
1. Functional area
1. Department
1. Section
1. Employee group
1. Empl grades
1. Empl category
1. Designation

### Leave & attendance
1. Leave type
1. Late penalties
1. Leave year
1. Leave profile


### Payroll
1. Calc methods
1. Income year
1. Allowance
1. Payroll rules
1. Payscale structure
1. Payscale
1. OT rounding rules
1. Control account Prs

### Employee funds
1. Employee fund profile
1. Financial year
1. Fund rules




