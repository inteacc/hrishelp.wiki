# Organization and compensation management

## 01. Job Position
A job position refers to a specific role within an organization that outlines the tasks, responsibilities, and qualifications associated with the position. It is a formal label assigned to a particular job within a company's organizational structure.

A vacancy refers to an open position or job opening within an organization that is available for recruitment and hiring. It represents a position that is currently unoccupied and needs to be filled with a suitable candidate.

### 01.1 Correction in Job Position
If there are any changes made in the Job position, the corresponding update in the Employee profile is done automatically. i.e. Job family, department, section, manager position, manager, etc.

## 02. Employee profile
There is a comprehensive set of information that can be maintained for employees. Some information is optional and some are mandatory since those mandatory information is critical to different modules in your HR systems.

There are many master data that need to be created before an employee can be created.


When an employee is created, the Job position is automatically populated by the respective employee profile.


## 03. Employee salary approval
In order put the employee's salary on approval check the field "ready for approval" in the Salary tab of the Employee profile. Once the salary is approved, the active employee will be included in the payroll processing automatically.


## 04. Job Confirmation
Click on the job confirmation menu and display the list screen like below. As you see there are two sections, on your left, the table shows the list of employees whose job confirmation is not done yet. On your right-hand side table, this shows confirmation in progress or completed, depending on what options you have selected from the radio-button options you have. 


<img width="1791" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/0276bf42-6ae9-4727-8e00-4715d3bee377">

To create a new job confirmation, you have the option to filter the employees from the left side table. Select the employee you want to create the job confirmation for and then click on the "Create job confirmation" button.


<img width="1526" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/a9170a74-2bd7-4a06-9ca5-534eee5ecd28">


A new pop-up screen will appear where you will find the respective employee information is already been populated automatically. You new need to enter the remaining information to initiate job confirmation.


## 04. Employee transfer:
When a Job position is selected in the employee profile, the related Job family or department is updated automatically in the employee profile screen while the section field is editable from a pull-down option for the user to select the right section.

When an employee is transferred from one position to another, the following actions are triggered automatically:
* All the direct report job positions' manager position is updated 
* All the employees of those direct report job positions are updated with the manager-employee accordingly 

## 05. Employee Separation
There are many different events by which an employee can be separated. In InteAcc HRIS, you will find the following different types of separation when you go to the respective screen:

There are a number of configurations done at different master data levels that can drive the separation process and calculation of final settlement of the outgoing employees.

As some separations are triggered by employees or employers and some are predefined or some type of separation is neither under the control of the employee nor employer, the financial settlement can vary depending on the separation type.

Notice period and the off-boarding process are defined at the [Employee category](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management/_edit#employee-category) level.


The employee separation entry in Inteacc HRIS can be done by the manager of the outgoing employee or the respective HR business partner. In general, when it is tendered by the employee, this transaction is created by the manager of that employee.


### Salary on hold for an outgoing employee
When a separation process is initiated, the [salary of the employee goes on hold](https://github.com/inteacc/erphelp/wiki/Payroll-management#salary-on-hold) automatically for the rest of the period. When the salary is processed, the outgoing employee's salary is calculated but it is not released for payment (automatic). However, in exceptional cases, the on-hold salary can be released if that month's salary is not processed thus it will be included in the salary sheet. However, in case it is not released before the salary is processed, a new payment process can be generated to pay the on-hold salary when required. If the on-hold salary is not paid, this goes to the final settlement automatically.

## Master data

### Job family

### Department

<img width="1168" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/b938af3d-ebc7-4130-b7fc-13c0b79ea54b">

## HR Coordinators

## Offboarding

### Offboarding activities

### Offboarding checklist

## Employee Group

## Employee grade

### Employee category

<img width="876" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/86b57bc5-0e2c-4c15-a884-f565cdc81dab">

### Designation

## Section
Sections are part of a department where one or more sections make a department. A section has a few important attributes that define the baseline of accounting journals and payroll cost classification e.g. cost center, GL account from control account etc.

<img width="947" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/1afcb2df-f23f-46c6-8e5c-fe3546d54785">

There is another type of Control account exists that defines general ledger-level journals for the payroll system. This is maintained at within the payroll module ([Payroll rules](https://github.com/inteacc/hrishelp/wiki/Payroll-management/_edit#payroll-rules) master data)
