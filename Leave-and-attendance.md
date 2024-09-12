# Leave and attendance

## 1.0 Leave application
The employees can submit their own leave application through the self-service menu. If there are some employees who don't have access to a computer or smartphone, the HR team can process leave entry too.

<img width="1634" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/51e0fa19-2791-461a-aff8-21272d0c527b">

### 1.1 Leave adjustments

Leave days can be adjusted through this transaction for very exceptional cases. 

<img width="1380" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/d1e947b3-2df7-4f99-8332-c3a600062bd0">
<br/>
<br/>
Note that, the leave types will be available for selection only those leave types that are marked to be "adjustable" as explained in [leave types and rules configuration](https://github.com/inteacc/hrishelp/wiki/Leave-and-attendance/_edit#leave-profile-and-rules-configuration) as you see in the image below:

<img width="1487" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/bd6d7d80-1be5-49a0-aa88-fc2075ca68e1">


## 2.0 Outstation duty application
Like live applications, employees can submit applications for working outside the usual location of the organization. Once approved, the daily attendance summary reflects on duty for the employee(s).


## 3.0 Employee work calendar schedule
For employees who are marked as "Schedule work calendar" in the Employee profile (tab: Leave and attend config), an automated work calendar can be scheduled and maintained from time to time. This work calendar will give the flexibility to change the work shift, or roster if any, change weekends of the employees, etc.

Here is a simple two steps process
### 3.1 Create a work schedule 


### 3.2 Generate a work calendar


## 4.0 Attendance log -Manual entry
There are events when attendance log may need manual entry or some group of employees may not have access to automated logs. Therefore, in order to update the system this manual option is available. There are two different options that can be used -

1. Create one by one employee/day
2. Generate mass-entries - multiple employees with a range of dates

### 4.1 Create manual entry - one by one

This is simply creating entries commonly used like clicking the create button to pop up the editor screen and fill in and save.

<img width="1387" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/ad924dfd-588a-4a07-bd28-92f93703acd3">

You can select employees from 
1) the machine code of the employee that used in the attendance system 
2) Employee code
3) Select the employee from the list of employee profiles (...)

When you select the employee, the work shift will be selected automatically which will come from the work schedule or employee profile.

You can choose either or both to be effective
* Update check-in time
* Update check-out time

You can also adjust the check-in and check-out time by using buffer time if needed.

### 4.2 Generate mass entries from a range of dates

Simple and easy steps:
- Select the date range and type of updates e.g. check-in or check-out or both and respective buffer times
- Click the "select employee" button and select employees

<img width="1335" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/021f4d31-07cb-489a-b45b-ba3d624c40c5">


You will see all the records have been generated 


## 5.0 Attendance adjustment
  

## 6.0 Daily attendance summary

## 7.0 Leave plan
Employees can plan their leave and share it with the supervisor. The respective supervisor will have visibility of the actual leave days and plan on the same intuitive calendar view.

### 7.1 Leave plan

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/061c3a49-c5b1-4a18-851d-aaa71b5bba6a">


### 7.2 Leave calendar view

<img width="2047" alt="image" src="https://github.com/user-attachments/assets/da4a81e8-f2aa-4255-87b5-5b170a36e9a8">

## 8.0 Workflow
Workflow is optional implementation. When implemented, you may choose one of 3 different options:

1) Simple workflow option
2) Workflow by workflow group
3) Workflow by leave type

### 8.1 Simple workflow option
Simply create a workflow with WFCategory "Leave application". This will automatically activate the workflow in leave application process.

<img width="2048" alt="image" src="https://github.com/user-attachments/assets/a7b2d04f-ad05-4431-bde9-f8fe5c90dd3a">

### 8.2 Workflow by workflow group
If you have a complex organization with a need for different workflow by employee group, then you can use this option. The workflow group contains a group of different workflow e.g. workflow for leave, loan etc., and the workflow group is assigned at the employee level.

<img width="1286" alt="image" src="https://github.com/user-attachments/assets/46fb6594-8394-449b-a205-592d7c176848">


### 8.3 Workflow by Leave Type
When your organization needs a more granular level of assigning approvers by leave type, use this option. In this option, you can define workflow by "leave profile line" type.

<img width="1765" alt="image" src="https://github.com/user-attachments/assets/1a66d395-9190-4d66-928e-e542d72b48db">

This field is optional. When you select, the respective leave type will use the selected workflow. If kept empty, the system will automatically use the leave workflow available.

## 10.0 Master data

### 10.1 Leave type
The leave profile allows you to define various types of leaves applicable in your organization, such as vacation leave, sick leave, maternity/paternity leave, and more. 
<img width="691" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/f34e6991-86bb-4a42-a303-fb3a4de4b3fc">


### 10.2 Leave profile and rules configuration
Within the leave profile, each leave type can have specific rules and settings associated with it.
Each employee is assigned a leave profile in the employee profile.

<img width="1044" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/c4605865-3811-4972-b963-c25dc1c60141">


As you may have noticed in the screenshot above, one leave profile generally holds many leave types and you can configure each leave type for the leave profile. If the leave policy varies from one group of employees to a different group, you may consider more than one leave profile to fit requirements.

To Create or modify the details configuration of a leave type, click on the create or edit button that will bring the following screen to maintain the leave type within the leave profile.

<img width="1410" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/493484d9-0a16-4b2c-9f34-17950a87c595">

#### Update leave bal ch holiday cal

When checked, if any employee transferred from 5 days a week to 6 days a week or the opposite, the system will recalculate the leave due days of the respective employees

<img width="1197" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/463295c4-4553-448c-b356-9b513a28c204">

Select the leave type and the characteristics of the leave type you want to configure with.
Here, let's discuss what those fields mean.


| #   | Feature                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|-----|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 01  | **Limit vary by service length**           | If you select this option you will notice a table appeared in the bottom area of the screen and will go away if unselected. When checked, select different scales of service length and related leave days. If selected, the system will automatically calculate the leave days entitled based on this config and the service length of the employee.                                                                                                                                                                                                                                                                                        |
| 02  | **Leave entitle period**                   | * Yearly: the day's calculation is based on a fixed number or days of a scaled number of days as the case may be. <br/> * Job tenure: fixed for the lifetime of employment in the company. Any days used earlier are deducted from the entitlement of the employee. <br/> * Depends on events: The leave is entitled only when any predefined events occur. If this option is checked, the #3, 4 & 5 will be relevant in defining the leave entitlement days limit and dependency.                                                                                                                                                          |
| 03  | **Event limit applicable**                 | If checked, this will mean that the leave type is used only when specific events occur. To further define the entitlement rules of the leave type, you will find two additional fields (#04 & 05) as described below.                                                                                                                                                                                                                                                                                                                                                                                         |
| 04  | **Event limit**                            | This defines the maximum number of days of leave entitled per such event.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 05  | **Max number of events**                   | This defines the maximum number of events allowed for calculating the entitled number of leave days.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 06  | **Leave without pay**                      | If the leave type is configured by checking this option, the payroll system will automatically deduct the salary for the days like this taken off by the employee.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 07  | **Can carry forward**                      | This confirms whether the leave type can be carried forward from one year to the next.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 08  | **Limit calc type**                        | Defines how the carry forward days limit will be calculated. <br/> * Max days - maximum fixed number of days that the system will automatically carry forward to the next leave year <br/> * Percentage of balance - % defined (#9 below) is applied to calculate the max and then applied.                                                                                                                                                                                                                                                                                                                                                          |
| 09  | **Carry forward limit**                    | This field is used for % or fixed days limit as to be defined in #8 above. This defines # of days that can be carried forward out of the current year's entitlement.                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 10  | **Carry forward overall limit**            | This indicates overall, from current and previous years' days, how many days can be carried forward.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 11  | **Consec days limit applicable**           | This defines that, if selected, when the leave days in one occurrence exceed the pre-defined number of days leave then it defines if there are any deductions. If this option is selected, a field "consec days limit" will appear where you set the limit.                                                                                                                                                                                                                                                                                                                                                  |
| 12  | **Enforcement rules**                      | * Restrict: If the leave application is for more than the set limit here, the system will not allow the applicant to submit the leave application. <br/> * Enforce document attached: The leave application system will not allow save/submit until the document is attached to the leave application as required. <br/> * Confirm document sent: The leave application systems will need the user to confirm that they have sent the relevant documents to the appropriate person (e.g. HR).                                                                                                                                                                 |
| 13  | **Count holidays in WE range**             | If checked, any weekend falling within the range of leave applied for will be counted as leave days. If not checked, it will be considered as the weekend.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 14  | **Prorate first year entitlement**         | Allows pro-rating the first year's entitlement based on the hire date.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 15  | **Min job length month**                   | Minimum job length in months required to qualify for leave.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 16  | **Min job length app day**                 | Minimum number of days of job length required for leave application.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 17  | **Number of days per period**              | Number of days entitled for leave, if not defined in the table.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 18  | **Encash in employees**                    | If checked, this will allow encashment of the leave balance.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 19  | **Encash in final settlement**             | If checked, this will allow the system to automatically calculate encashment of the leave days balance.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 20  | **Leave entitlement adjustable**           | This will allow the authorized person to adjust the entitlement days as a special case. The leave types defined as adjustable are available for selection in the leave adjustment screen.                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 21  | **Leave availability**                     | This option indicates when the leave days are available to use.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |



### Late penalty
You can define one or many different late penalty rules that can be applicable to different employees.
The company may have no late penalty or the late penalty can be defined as deducting leave days entitled and/or deduction of salary. The late penalty rules defined here are used in configuring different [employee categories](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#employee-category) that can be different from company to company and employee category by category.

In Late penalty profiles, you can define the rule related to "max penalty-free" late days in a month and define the rules related to additional late days e.g. deduction of different kinds of leaves, or even define deduction of salary. When configured, all these rules are followed by the system in calculating penalties as well and exceptions can also be accommodated e.g. waiving an employee from such automation.

## Workshift

<img width="1478" alt="image" src="https://github.com/user-attachments/assets/f87543e0-d98d-41dc-b984-e3aa7249186a">


| Field name      | Description                      |
|--------------|----------------------------------|
| Check-in early start minute    | The number of minutes before the work shift start time an employee can check in to be present. If the machine log time is earlier than the minutes earliest defined then the system will ignore that log. |
| Check-out end max minute    | Similar to the above, by adding the defined minutes the time will be the max time by when an employee should log out. Otherwise, the employee will be considered single-punch. |
| Finish time    | The standard finish time of the work-shift |
| Gross hours    | Gross number of hours, simply the hours between the start time to end time |
| Break time start    | To define when the shift break-time will start e.g. lunch hour start time |
| Break time minutes    | Define the duration of break in minutes |
| Net hours    | Gross hours less break time |
| Grace minute late    | Maximum number of minutes late beyond which the employee is no longer considered to be on-time, will be considered late or even more based on the late duration |
| Tol minute half day present   | Tolerance munites to be absent half-day. If an employee's attendance is late more than this tolerance, the employee will be considered half-day present |
| Max half day deduct    | Maximum number of half-days allowed for deduction beyond which it will be considered full-day deduction |
| Grace minute absent    | Maximum number of minutes late beyond which the employee will be considered absent for the day |
| Night shift    | Check if the shift is considered as a night shift |
| Early out as absent    | Check this option if any employee of this shift to be considered absent if the employee leaves the workplace earlier than the official end time of the shift. |
| Single punch as absent    | Check when an employee is considered absent in case of single punch |
| Punctual attendance criteria    | Setup criteria to measure the employee has punctual attendance |
| OT rounding rule    | Define the rule as to how the overtime will be rounded off |
| Flexi-hour | Check if this work shift is considered flexi-hour |


