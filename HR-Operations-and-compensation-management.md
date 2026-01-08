# A- Organization

## 01. Job profile
A "job profile" typically refers to a detailed description of a specific job role within an organization. It outlines the responsibilities, duties, qualifications, skills, and other requirements associated with the position. Job profiles are used for various purposes including recruitment, performance evaluation, and career development.

Here are some common elements found in a job profile:

* Job Title: The official title of the position within the organization.
* Job Summary/Objective: A brief overview of the purpose and objectives of the job role.
* Key Responsibilities: A list of main tasks and duties that the employee is expected to perform as part of the job.
* Required Qualifications: Educational background, certifications, and any other qualifications necessary for the role.
* Skills and Competencies: Specific skills, abilities, and competencies required to perform the job effectively.
* Experience: Desired level of prior experience in a similar role or industry.
* Reporting Structure: Information about who the position reports to and who might report to the position.
* Working Conditions: Details about the working environment, hours, travel requirements, etc.

<img width="1264" alt="image" src="https://github.com/user-attachments/assets/44b901d8-8a09-4cb1-b3fb-36f144128288" />


Job profiles serve as a guideline for both employers and employees. For employers, they help in attracting suitable candidates, setting performance expectations, and facilitate performance evaluations. For employees, they provide clarity on job expectations and help in career planning and development.

### Job profile access by Job family
Job profiles can be maintained by Job family that can be controlled through the row-level access of Job Family. If the row-level access on Job Family is maintained, the users will be able to see and manage Job profiles by their authorized Job families.


## 02. Job Position
A job position refers to a specific role within an organization that outlines the tasks, responsibilities, and qualifications associated with the position. It is a formal label assigned to a particular job within a company's organizational structure.

Here is a relationship between a job profile and job position:
<img width="769" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/7aa8efa8-1dd3-4b3c-bf2d-88d4f4d96f8d">

A vacancy refers to an open position or job opening within an organization that is available for recruitment and hiring. It represents a position that is currently unoccupied and needs to be filled with a suitable candidate.

### 02.1 Correction in Job Position
If there are any changes made in the Job position, the corresponding update in the Employee profile is done automatically. i.e. Job family, department, section, manager position, manager, etc.

## 03 Organization chart
Organization chart is generated automatically based on the Job Position hierarchy.
<img width="1264" alt="image" src="https://github.com/user-attachments/assets/fee11cfb-b0a3-4ac7-9ef5-da17f3d6ee11" />

## 04. Employee profile
There is a comprehensive set of information that can be maintained for employees. Some information is optional and some are mandatory since those mandatory information is critical to different modules in your HR systems.

There are many master data that need to be created before an employee can be created.

When an employee is created, the Job position is automatically populated by the respective employee profile.

Some important fields of employee profile are:
1. Employment status: This field is used to indicate if the employee is Active or in some other status. This field is very important to have the salary of an employee processed in payroll.
1. Join date actual: This field is used to calculate the length of service and different entitlements defined based on the length of service. The first month's salary is also dependent on this date to calculate the partial month's salary.
1. Company, Operating location, etc.: These fields are in the "Organization" tab. that identifies where an employee belongs to.  
1. Payroll group: This is in the employment tab. This is used to classify and assign different employees in defining payroll rules.
1. Employee grade, sub-grade: this is used to guide employee compensation and promotion
1. Employee category: Different payroll rules are also defined at the employee category level. This is a very important field in the employee profile.

1. The usage of the following fields in the "Leave & attend config" tab:
- Attend card ID: Use this field to have a reference field in the attendance system as employee ID.
- Schedule work calendar: If checked, the employee will be included in work calendar scheduling
- Attend latitude and longitude: Used when the mobile apps is used for attendance.
- Holiday calendar: Holiday calendar for the employee
- Leave calendar: Leave calendar applicable to the employee
- Leave profile: Leave profile applicable to the employee
- Work shift rotated: Check for those employees who works in shifts
- Work shift: Default shift of the employee
- Weekend day name: Default weekend of the employee
 
Salary is also defined in Employee profile in "Salary" tab

Special Employee Group:
This is from Hierarchy as maintained under the master data (Master data > General > Hierarchy):

<img width="1291" alt="image" src="https://github.com/user-attachments/assets/223c698d-4e11-4bf3-99ab-c74d47b58a7e" />

This special employee group may have many uses like it is used to filter employees in [Work Calendar](https://github.com/inteacc/hrishelp/wiki/Attendance-management#81-employee-work-calendar-schedule) and this is maintained under [Master Data](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#1052-special-employee-group)

## 05. Job Confirmation
Click on the job confirmation menu and display the list screen like below. As you see there are two sections, on your left, the table shows the list of employees whose job confirmation is not done yet. On your right-hand side table, this shows confirmation in progress or completed, depending on what options you have selected from the radio-button options you have. 


<img width="1791" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/0276bf42-6ae9-4727-8e00-4715d3bee377">

To create a new job confirmation, you have the option to filter the employees from the left side table. Select the employee you want to create the job confirmation for and then click on the "Create job confirmation" button.


<img width="1526" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/a9170a74-2bd7-4a06-9ca5-534eee5ecd28">


A new pop-up screen will appear where you will find the respective employee information is already been populated automatically. You new need to enter the remaining information to initiate job confirmation.


## 06. Employee transfer:
When a Job position is selected in the employee profile, the related Job family or department is updated automatically in the employee profile screen while the section field is editable from a pull-down option for the user to select the right section.

When an employee is transferred from one position to another, the following actions are triggered automatically:
* All the direct report job positions' manager position is updated 
* All the employees of those direct report job positions are updated with the manager-employee accordingly 

## 07. Employee Off-boarding (Separation)


#### There are several kinds of separation - 
* Retirement
* Redundancy
* Resignation
* Termination
* Death
* Dismissal
* Discharge
* Retrenchment

#### Off-boarding journey

<img width="1268" alt="image" src="https://github.com/user-attachments/assets/32a4b107-ecd9-49fa-ba24-df155c81bd6b" />


### 7.1 Employee Separation
There are many different events by which an employee can be separated. In InteAcc HRIS, you will find the following different types of separation when you go to the respective screen:


There are several configurations done at different master data levels that can drive the separation process and calculation of final settlement of the outgoing employees.

As some separations are triggered by employees or employers and some are predefined or some type of separation is neither under the control of the employee nor employer, the financial settlement can vary depending on the separation type.

Notice period is defined in the employee category

The employee separation entry in Inteacc HCM System can be done by the manager of the outgoing employee or the respective HR business partner. In general, when it is tendered by the employee, this transaction is created by the manager of that employee.

#### Menu of Employees: Self-Service > Resignation Submission

#### Menu for Manager as supervisor: Organization > Employee Separation - Manager

#### Menu for HR Business Partner: Organization > Employee Separation - HR BP

#### Menu for HR Business Partner: Organization > Employee Separation - HR Admin

<img width="226" alt="image" src="https://github.com/user-attachments/assets/52eafa9a-aed3-49de-ab56-f9443fb6e529" />



Standardized Detail Edit screen for all users:

<img width="1232" alt="image" src="https://github.com/user-attachments/assets/aaa0c2de-cda9-46f6-9900-9b78e7413b63" />


The off-boarding activity tasks are automatically populated based on the last working date of the employee and off-boarding checklist applicable. The task plan start and end dates are automatically calculated based on the OnOffboardActivity related as well as the rules defined in the respective checklist.


### 7.2 Off boarding process

Off-boarding process is defined through the off-boarding checklist sequentially that starts after acceptance of the separation.

When an employee's separation is initiated, off boarding tasks are generated which is assigned to different task owners when approved. This is generated on the basis of the respective Off-boarding Checklist as defined [in this master data section](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#120-off-boarding-configuration).

The off-boarding checklist is defined at the combined mapping Company, Operating Location, Employee category and Separation type level.

<img width="1235" alt="image" src="https://github.com/user-attachments/assets/09f7d113-82c7-4a47-82bb-e3e29ba33ae6" />

You can update one or multiple On-boarding/Off-boarding checklist, thanks to the options as below:

<img width="1310" alt="image" src="https://github.com/user-attachments/assets/4118bbcc-00f5-4096-9796-a8b4c0a66ad1" />



### 7.3 Off boarding without a final settlement
A separation may have two broad route. In special situations, a separation can be very straight-forward i.e. just closing the employee's account. This is specially done when the employee is separated in a short period of employment and company do not expect the employee will have any end of service benefits.

<img width="1601" alt="image" src="https://github.com/user-attachments/assets/25a11063-8a0c-4a66-be7d-e37c2c55275d">


### 7.4 Off-board activity status tracking
This is automatically generated by the system and assigned to respective action owners according to how it is configured. This checklist activity is created when the separation of an employee is approved.

The persons assigned with the checklist actions will have it in their action list. When the action is taken, the action owner updates the status and thus the final settlement makes progress automatically.

<img width="1791" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/0ba00fc4-5728-45b4-b40b-0c5fd73f9406">

The checklist activity owner has the option to claim any deduction during the clearance process in the same menu which will be added to the final settlement automatically.

Note that-
* The activity tasks are only visible when the separation is Approved (from in workflow)
* Some activities are assigned after the task is visible e.g.Change hand-over to/receiver to be assigned by the respective Manager or HR Business Partner


### 7.5 Automatic actions / calculation before approval
When a separation process is initiated, the following actions are initiated automatically:

1. Employee profile status is changed to "Separation-in-progress"
1. Workflow for approval is initiated with respective workflow defined
1. The Job Position status is changed. In this case, the job position becomes available to hire

<img width="1231" alt="image" src="https://github.com/user-attachments/assets/001b7770-a9a9-4c22-9d5c-e47eb04ef3b1" />

Individuals who are tasked can easily monitor pending tasks and deadline. The HR coordinator also has a full-visibility on the activities across the organization on the off-boarding process and activities.


### 7.6 Automatic initiations of the final settlement when approved

When the separation is approved, the following activities will be initiated automatically

1. Salary is on hold 
1. Final settlement process of the employee
1. Final settlement of Employee’s provident fund, if any
1. Final settlement of Employee’s gratuity, if any
1. Final settlement of deposit pension scheme (DPS)

The detail entitlement and calculation is explained in the respective module's documentation.

This has been explained in section 6.8 and the [fund module](https://github.com/inteacc/hrishelp/wiki/Employee-funds-management#40-final-settlement).

### 7.6.1 Salary on hold for an outgoing employee
When a separation process is initiated, the [salary of the employee goes on hold](https://github.com/inteacc/erphelp/wiki/Payroll-management#salary-on-hold) automatically for the rest of the period. When the salary is processed, the outgoing employee's salary is calculated but it is not released for payment (automatic). However, in exceptional cases, the on-hold salary can be released if that month's salary is not processed thus it will be included in the salary sheet. However, in case it is not released before the salary is processed, a new payment process can be generated to pay the on-hold salary when required. If the on-hold salary is not paid, this goes to the final settlement automatically.


## 7.7 Employment and Job position during separation



| Sl. | Activity                                                   | Status                                                     | Organization Impact                                    | Hiring Impact                                    |
|-----|------------------------------------------------------------|------------------------------------------------------------|------------------------------------------------------|-------------------------------------------------|
| 1   | When an employee's separation is initiated                 | a) **Employee profile**: Employment status = "Separation in progress" <br> b) **Job Position status**: "Separation in progress" | None | Hiring process may begin for the soon-to-be-vacant role |
| 2   | When the separation document is deleted before approval.   | Both Employee profile and Job Position status become active and filled in respectively. | No impact, as the employee remains active | Hiring process option is closed |
| 3   | When final settlement is Approved.                         | a) **Employee profile**: Status becomes "Separated" <br> b) **Job Position status**: "Separated" | The Job position becomes vacant. Manager's manager becomes the manager of direct report employees | Job position is now officially open for hiring |
| 4   | If the separation process is initiated with FS clearance.  | Both the employee profile status and job status become "Separated". | The Job position becomes vacant. Manager's manager becomes the manager of direct report employees | Job position is open for hiring |
| 5   | When the separated position is filled in  | Both the employee profile status and job status become "Active".  | The employees manager is restored from manager's manager for those positions reported directly to manager's manager during vacancy  | - |


## 7.8 Final settlement
When an employee's separation with the company is approved, final settlement is initiated automatically.

<img width="1760" alt="image" src="https://github.com/user-attachments/assets/3b05c693-4678-453e-9c72-ec2a9b5935d9" />

In final settlement, a number of different account is taken into consideration within the final settlement process as below: 

* Notice pay days and amount calculation, with option to waive the notice pay penalty, if any
* Earned leave days and amount calculation
* Unpaid salaries and bonus
* Loan balance (Company and provident fund), if any
* Provident fund balance
* Gratuity fund balance
* DPS fund balance (if any)

### 7.8.1 Final settlement process-flow overview across HCM system



### 7.8.2 Final settlement
The final settlement is calculated automatically after it is created automatically at the moment of approval of the employee separation. 

<img width="1424" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/8a5bec34-f3dc-4ee7-a7d7-54da9e05a963">

All the financial dues and obligations are automatically populated by the system and the net amount is calculated. However, to keep control of consistency and integrity, the workflow for the approval of the final settlement can be initiated only when the mandatory checklist activities are completed.


Amount due report from different department and their clearance status is clearly visible in final settlement:

<img width="1245" alt="image" src="https://github.com/user-attachments/assets/cac31883-88c9-49d6-a97a-9e401230d608" />


## 7.9 Amount payable 
Net amount payment is calculated across funds and salary payable.


# 8.0 Suspension

Employee can be suspended from regular job when there is a HR decision due to some ongoing investigation.

<img width="1004" alt="image" src="https://github.com/user-attachments/assets/1a66c22f-4b53-47e9-982d-f264ef56218d">




# B - Compensation management

## 9.1 Initial salary of the employee
The initial salary of any new employee is updated directly when the employee profile is created (tab: Salary).

<img width="1794" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/ae17498e-955a-41e9-9fe7-0a82c400f964">

Description, option, and usage of the fields:

| Field                    | Description and usage                                                                                     |
|--------------------------|-----------------------------------------------------------------------------------------------------------|
| Pay type                 | The options are - <br/> - Pay scale <br/> - Consolidated monthly <br/>                                    |
| Pr pmt method            | The payroll payment method is user-defined. For example, direct bank transfer, payment in cash, etc.       |
| Pr pmt method second.    | Secondary payment method, if required. The options are the same as to "Pr pmt method" above.                 |
| Pay overtime             | If this option is checked, the payroll system will automatically calculate overtime allowances of the employee based on hours of overtime worked and the configuration of overtime calculation rules defined. When you create a new employee, this field is automatically inherited from the [employee category](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management/_edit#employee-category) selected. However, you can turn it on or off anytime as appropriate.                                  |
| 

### Employee salary approval
In order to put the employee's salary on approval check the field "ready for approval" in the Salary tab of the Employee profile. Once the salary is approved, the active employee will be included in the payroll processing automatically.

## 9.2 Annual Salary review
Annual salary review is generally done once a year based on the performance rating of the employees which is the result of employee performance appraisal. 

### Salary review event
As the first step of the salary review, the salary review event should be created that specifies the salary increment budget and % of rewards against different performance ratings.


### Salary review and calibration
When the performance management module is used within Inteacc HCM systems, the performance rating is automatically imported into the annual salary review system. However, in the absence of a performance rating or if the performance module is not used, the managers have the option to update the performance ratings of the employees with his/her scope within the annual review screen.

There are two simple steps to complete the process:
- Manager 

### Salary increase effective from past date
If the salary increase effective date is in the past for which the salary is already processed, there will be a salary increment document created automatically that you can see from "Payroll > Salary incr arrears" menu. The absolute amount will be also calculated when salary is processed.

This arrear calculation will include also the employee/employer's contribution to the funds (provident fund, gratuity fund etc.)

### 9.3 Salary review and promotion - ad-hoc
Salary review and promotion can also be done beyond the annual salary review on ad-hoc basis. Just use the menu option for Salary Incr/promotion.

### 9.4 Posing salary incr/promotion
Salary reviews and promotions should always be posted after the effective date. Ideally, the effective date is on or before the next payroll start date. 

Example 1: 
The effective date is 1st July and the payroll dates are from 1st Jul to 31 Jul then this incr/promotion can be posted anytime after the salary June is processed and ready for payment.

Example 2:
The effective date is 16th July and the payroll dates are from 1st Jul to 31 Jul then this incr/promotion can be posted anytime after the salary July is processed and ready for payment.

If the effective date is in the past for which the salary payment is already processed/ready for paymemt then the arrear salary will be calculated automatically as explained [in payroll module](https://github.com/inteacc/hrishelp/wiki/Payroll-management#arrear-salary-calculation) 



# 11 Master data

In an organizational context, "functional area," "department," "section," and "job family" are terms that often refer to different aspects of the organizational structure and roles within an organization. Here's an overview of each term and their differences:

## 11.1 Functional Area:
A functional area refers to a specific area or domain of expertise within an organization where similar types of work are performed. Examples of functional areas include finance, human resources, marketing, operations, sales, IT, and customer service. Functional areas are typically organized based on the core activities or functions that contribute to the overall goals of the organization.

## 11.2 Department:
A department is a distinct division or unit within an organization responsible for carrying out specific functions or activities. Departments are often organized based on functional areas and are responsible for managing related tasks, projects, and resources. For example, within the finance functional area, there may be departments such as accounts payable, accounts receivable, budgeting, and financial reporting.

<img width="1168" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/b938af3d-ebc7-4130-b7fc-13c0b79ea54b">

## 11.3 Section:
A section is a subdivision or smaller unit within a department or functional area. Sections are often used to further organize and manage specific tasks, projects, or teams within a department. For instance, within the marketing department, there may be sections dedicated to advertising, public relations, market research, and digital marketing.

A section has a few important attributes that define the baseline of accounting journals and payroll cost classification e.g. cost center, GL account from control account, etc.

<img width="947" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/1afcb2df-f23f-46c6-8e5c-fe3546d54785">

There is another type of Control account exists that defines general ledger-level journals for the payroll system. This is maintained at within the payroll module ([Payroll rules](https://github.com/inteacc/hrishelp/wiki/Payroll-management/_edit#payroll-rules) master data)

| Field name          | Description and usage                                                                                 |
|---------------------|-------------------------------------------------------------------------------------------------------|
| Department          | Name of the department under which the section is structured                                           |
| Cost center         | The Cost center assigned to the Section. This cost center is used to process the Automatic journal of the payroll |
| Control account pr. | The [Control account pr ](https://github.com/inteacc/hrishelp/wiki/Payroll-management#control-account-pr) is used to classify payroll cost in different GL accounts for the [employees](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#02-employee-profile) under the section.   


## 11.4 Job Family:
A job family is a grouping of related job roles or positions within an organization that share similar characteristics, skills, and responsibilities. Job families help organizations classify and organize various roles based on common traits and career paths. Examples of job families include administrative support, engineering, information technology, sales, and management. Within each job family, there may be different job titles and levels representing various stages of career progression and expertise.

In summary, functional areas represent broad domains of expertise, departments are units responsible for specific functions, sections are subdivisions within departments, and job families group related roles based on common characteristics. These elements collectively contribute to the organizational structure and hierarchy of an organization.


## 11.5 Employee Group
### 10.5.1 Employee group


### 11.5.2 Special Employee Group

This special employee group is subset of Hierarchy, with Hierarchy type "Employee" as below:

Menu path: Master data > General > Hierarchies

<img width="1465" alt="image" src="https://github.com/user-attachments/assets/5a0249c5-4011-4a6a-a9e0-3e8a52ec12f8" />

This special employee group may have many uses like it is used to filter employees in [Work Calendar](https://github.com/inteacc/hrishelp/wiki/Attendance-management#81-employee-work-calendar-schedule)

If you click "Create Child", the parent level and company will be selected automatically.

## 11.6 Employee grade

Define the grade and sub-grade of the employees.

For each Job grade, you may have one or many Empl grade defining variety of Sub-grade (slab) and salary ranges based on the diversified needs of the company or group of companies.

<img width="2042" alt="image" src="https://github.com/user-attachments/assets/6868f157-bd33-4350-b413-46a16d2b658e">


## 11.7 Employee category
Employee category plays a very important role in terms of HR and pay rules configuration.
<br/>

<img width="1424" alt="image" src="https://github.com/user-attachments/assets/c8b6a039-22a2-4311-8c06-0ddb52af5fae">

Each employee category should be configured with different attributes and rules which is grouped as follows:

* Employee group rules
* Work away rule
* Offboard checklist

### 11.7.1 Employee group rules
The employee group rules defined under each employee category has the following attributes which is classified into two.

* Employee category-group attributes - maintained at group level
* Employee category-group attributes - initially maintained at group level by finally maintained at employee level

 
<img width="1002" alt="image" src="https://github.com/user-attachments/assets/8f87ee23-7876-4f7c-af87-13d77c057e56">


## Employee Category Configuration Options

| SL | Attribute Name                    | Description                                                                                                                                                          | Also Maintained at Employee Level |
|----|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| 1  | **Company**                       | Selects the company applicable to the employee category.                                                                                                              | Yes                               |
| 2  | **Employee group**                | Selects the employee group under this category.                                                                                                                       | Yes                               |
| 3  | **Schedule work calendar**        | Generates a daily work calendar for employees. The calendar can be maintained for changes like weekend shifts or work shift changes.                                   | Yes                               |
| 4  | **Work shift rotated**            | Specifies if the employee group works in rotating shifts.                                                                                                             | Yes                               |
| 5  | **Pay overtime**                  | Automatically calculates overtime hours and allowance during salary processing.                                                                                        | Yes                               |
| 6  | **Update leave bal ch holiday cal**| Updates the leave balance if the holiday calendar changes for the employee group.                                                                                      | No                                |
| 7  | **Empl group change holiday cal** | Allows changing the holiday calendar for the employee group.                                                                                                          | No                                |
| 8  | **Holiday calendar default**      | Defines the default holiday calendar for employees under this category.                                                                                               | Yes                               |
| 9  | **Leave profile male**            | Defines the leave profile for male employees under this category.                                                                                                     | Yes                               |
| 10 | **Auto approve leave**            | Automatically approves leave requests for male employees in this category.                                                                                            | No                                |
| 11 | **Leave profile female**          | Defines the leave profile for female employees under this category.                                                                                                   | Yes                               |
| 12 | **Auto approve outst**            | Automatically approves leave requests for female employees in this category for outside/outstation leaves.                                                            | No                                |
| 13 | **Impose late penalty**           | Imposes a late penalty for employees under this category based on defined rules.                                                                                       | No                                |
| 14 | **Late penalty**                  | Defines the late penalty rule applicable to employees in this category.                                                                                               | No                                |
| 15 | **Impose absent penalty**         | Imposes an absent penalty for employees under this category based on defined rules.                                                                                    | No                                |
| 16 | **Absent penalty**                | Defines the absent penalty rule applicable to employees in this category.                                                                                             | No                                |
| 17 | **Absent deduct calc method**     | Defines the calculation method for deducting pay for absent employees.                                                                                                | No                                |
| 18 | **Control account**               | Specifies the control account for wages and salaries of employees in this category.                                                                                    | No                                |
| 19 | **Seniority loss applicable**     | Indicates whether seniority loss is applicable for employees under this category.                                                                                      | No                                |
| 20 | **Seniority loss rule**           | Defines the seniority loss rules for employees under this category based on their leave without pay (LWOP) days or working days. Seniority loss rule has been defined in [employee category-group master data](https://github.com/inteacc/hrishelp/wiki/Leave-management#104-seniority-loss-due-to-taking-leave-without-pay)                                      | No                                |



### 11.7.2 Other usage of employee category & employee group
Apart from use of Employee category and group as explained above, it is also used in payroll module in defining the [Allowance rates](https://github.com/inteacc/hrishelp/wiki/Payroll-management#52-allowance-rates) where different allowances entitlements and calculation methods are configured.


## 11.8 Designation


## 11.9 HR Coordinators

## 12.0 Off-boarding configuration

When the separation is approved, the Inteacc HCM system automatically creates off-boarding activities and the final settlement document.

### 12.1 Off-boarding activities
Offboard activities are used to define the checklist which is user definable.

<img width="1229" alt="image" src="https://github.com/user-attachments/assets/9f629b94-981d-4a18-afbd-1559dabf0857" />


The Off-boarding activities can run sequential or in parallel with other off-boarding activities i.e. it is Depends on one or more other activities, add then as shown in the screen-shot above.


### 12.2 Offboarding Checklist
You may have one or many sets of checklists to suit and configure the different checks and controls necessary for the outgoing employees' clearance and settlement of dues.

<img width="1227" alt="image" src="https://github.com/user-attachments/assets/b6b6274d-3b1c-4c0c-8637-670e8042116b" />

In this example, Admin clearance activity is dependent on two other activities e.g. Security and Departmental clearance. Therefore, the start date will be updated only when the Security and departmental clearance is done and on the basis of rule defined for the Admin clearance i.e. grade period to start, if any, activity days etc. The planned finish date is also being calculated accordingly.


When setting up the checklist you will have the option to make any activity in the checklist mandatory for approval of the final settlement.


