
## 5.0 Attendance adjustment
  

## 6.0 Daily attendance summary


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

## 4.3 Attendance tracking and configuration

### 4.3.1 Attend tracking options
Attendance can have three different option to be chosen from for an employee i.e.

<img width="624" alt="image" src="https://github.com/user-attachments/assets/9045a54f-e115-4edd-91eb-ad45d1913cb7">

### Not monitored
When an employee is assigned with this type of tracking, irrespective of type of attendance in place, the attendance of the respective employees is not going to impact salary or leave entitlements. Senior management can be employees under this employee category.

### Standard monitored
When this attendance monitoring type is assigned, the employee's salary or leave days can be penalized through setting up additional rules.

### Manual entry exception only
This type is also within the scope of monitoring attendance but used only when there is no automated attendance implemented. In such case, only late in/out would be fine. However, when the employee is entitled to overtime, attendance entry with in/out time will be required as the overtime hours is calculated automatically from the attendance log.

### 4.3.2 Attend tracking type at Operating location
The attend tracking type linked to operating location. But of course it is only used at employee level. When you created an employee, the attenTrackingType is automatically copied into employee profile level.

Go to Attend Config to maintain at Operating location level (Master data > Leave & attendance > Attend config):

<img width="1767" alt="image" src="https://github.com/user-attachments/assets/91510227-7d7f-4acc-8129-9f539819f92f">

### 4.3.3 Maintenance at employee level

<img width="1764" alt="image" src="https://github.com/user-attachments/assets/963b9986-0926-4c7a-b791-d021787f5fa5">


# 3.0 Overtime


## 3.1 Overtime plan use config
If you want to use overtime plan option, first step to configure overtime plan is to check the option in the Payroll rule.

<img width="1801" alt="image" src="https://github.com/user-attachments/assets/c1ecfb2a-f3f5-41f3-8c38-d4e1eae927ca">

## 3.2 Overtime entitlements
You can maintain the list of employees who are entitlement for the overtime. (Master data > Payroll > Overtime entitlements)

<img width="2044" alt="image" src="https://github.com/user-attachments/assets/1a0d874c-2bd4-491f-ab01-73427cb4dcb0">

When you select one or more rows, A couple of buttons will appear to choose action from to add or remove from overtime entitlements.

## 3.3 Overtime Schedule (plan)
From Attendance module Select Overtime schedule and create the overtime schedule for the day and operating location. When you click on the "Select employee" button, the popup window will display only those employees who are entitled for the overtime.

<img width="1790" alt="image" src="https://github.com/user-attachments/assets/8c04b458-a4f9-49aa-8525-2e10289d2e26">


## 3.4 Overtime plan hours in attendance summary

When you have done the above config and plan, the system will automatically gather the overtime hours plan as per the Overtime schedule.

<img width="1794" alt="image" src="https://github.com/user-attachments/assets/c52102fb-c7be-468e-9fb1-375afe112e88">

## 3.5 Overtime in Payroll
If you manage the overtime schedule, employees and overtime hours will be controlled through the overtime schedule i.e. only those employees who are included in the overtime schedule will be allowed to get overtime for the maximum hours scheduled for that date.



