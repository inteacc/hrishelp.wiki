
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

