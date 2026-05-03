# USER JOURNEY

## **10.2.1 Attendance Module Flow**


| **Stage** | **Process** | **Description** | **Key Rules** |
|----------|------------|-----------------|--------------|
| Master Setup | Holiday Configuration | Define holiday, assign to holiday calendar, and build holiday calendar detail | Holiday calendar must exist before attendance processing; weekend and half-day must be defined |
| Master Setup | Workshift Setup | Configure shift start/end, break time, grace time, late/early rules, OT rounding | Break time affects OT; grace affects late calculation |
| Master Setup | Attendance Tracking Setup | Define tracking type: Not Monitored / Standard Monitored / Exception Only | Exception-only = Present by default unless exception entered |
| Employee Setup | Employee Profile Configuration | Assign work shift, holiday calendar, schedule work calendar flag, tracking type, OT entitlement | Missing setup leads to incorrect attendance calculation |
| Schedule Assignment | Employee Schedule Assignment | Maintain effective-dated schedule records | Same effective date = update; new date = new row; system uses latest valid record |
| Schedule Assignment | Roster Decision | Determine whether employee is roster-based | Non-roster → auto-generate calendar; roster → manual maintenance |
| Work Calendar | Work Calendar Generation | Generate daily work calendar based on shift, holiday, and assignment | Must exist before attendance processing; acts as base input |
| Attendance Input | Machine Log | Capture biometric/device attendance logs | Raw input; may be overridden by corrections |
| Attendance Input | Temporary Card | Manual temporary attendance capture | Used when device is unavailable |
| Attendance Input | Attendance Missed Application | Employee submits missing attendance request | Overrides missing logs upon approval |
| Attendance Input | Manual Attendance Entry | Direct manual entry by admin | Highest priority input |
| Attendance Input | Exception-only Attendance | Attendance recorded only for exceptions | Default present if no exception |
| Attendance Input | Outstation Duty | Employee working outside office | Treated as present |
| Attendance Input | Work Away Office | Remote work entry | Treated as present |
| Attendance Input | Leave / Suspension / Holiday Adjustment | Leave, suspension, special holiday, weekend swap | Overrides attendance status |
| Processing | Step 1: Data Integration | Combine attendance logs with work calendar | Missing logs may result in absent |
| Processing | Step 2: Attendance Calculation | Calculate present, absent, late, early out, leave, holiday, weekend, OT | Based on shift, rules, tracking type, and calendar |
| Output | Attendance Summary View | Final daily attendance status | Used for reporting and review |
| Output | Late Notification | Generate late alerts | Based on late rules |
| Output | Overtime Calculation | Compute overtime hours | Based on OT rules and eligibility |
| Output | Late / Absent Penalty | Apply penalty rules | Driven by company policy |
| Output | Payroll Attendance Input | Feed attendance data into payroll | Critical for salary calculation |
| Control | Payroll Protection | Lock attendance after payroll stage | Prevents modification after payroll processing |



# 1.0 Outstation duty
Whan any employee goes to another operating location on business purpose or in business travel, employees should use this option to notify manager as well as keep the attendance unimpacted. The individual employee can apply from self-service. The employees who do not have access to the application for any reason, may apply through the HR or designated staff as may be denied by the company. 

<img width="1201" alt="image" src="https://github.com/user-attachments/assets/af39ab88-5f67-4341-88b0-6f20e9ef784c">

* When employee access to this screen the user's own name is automatically loaded and uneditable. However, if HR/admin user logs in to apply for others then the employee field becomes editable.

* The application can be for full day(s), AM, PM etc.

* When workflow is activated, individual employee has to submit for approval i.e. click on the submit button so that the application is routed to the approvers as defined for this type of applications.

* When attendance summary is processed, the Outstation duty days are reflected in the attendance summary daily for the employee as there will be no attendance log in most cases.


# 2.0 Work away office
Individual employees can submit application for working away office (work from anywhere) if entitled for as per the company policy.

<img width="1511" alt="image" src="https://github.com/user-attachments/assets/50b0857e-1e31-4122-b009-26807481cdf1">

The individual employee can apply from self-service. The employees who do not have access to the application for any reason, may apply through the HR or designated staff as may be decided by the company.

* When attendance summary is processed, the workaway office is reflected in the attendance summary daily for the employee as there will be no attendance log in most cases.

* When employee access to this screen the user's own name is automatically loaded and uneditable. However, if HR/admin user logs in to apply for others then the employee field becomes editable.

* When workflow is activated, individual employee has to submit for approval i.e. click on the submit button so that the application is routed to the approvers as defined for this type of applications.



# 3.0 Temporary attendance card
When any employee lost his/her ID card or forgot to bring the card to office, a temporary card can be issued by only specific user(s) authorized.

<img width="1414" alt="image" src="https://github.com/user-attachments/assets/78f21005-1f34-4c40-afde-edb3d12feba7">

When attendance summary is processed, this temporary card's log is taken into consideration for the day's issued for.

# 4. 0 Attendance missed application
If any employee misses logging into the machine for attendance this option can be used to regularize it. 

<img width="1429" alt="image" src="https://github.com/user-attachments/assets/22a19219-bbb5-4102-b428-b65f4a896cc0">


* When attendance summary is processed, this reconciliation is taken into consideration by the system automatically.

* When employee access to this screen the user's own name is automatically loaded and uneditable. However, if HR/admin user logs in to apply for others then the employee field becomes editable.

* When workflow is activated, individual employee has to submit for approval i.e. click on the submit button so that the application is routed to the approvers as defined for this type of applications.

## 4.2 Quick mode of attendance missed entry

Left panel is used to filter data before the In/Out time is updated.

<img width="1301" alt="image" src="https://github.com/user-attachments/assets/f1ba0080-d273-4e37-b63f-c4973ff63cf6" />

When it is created, Attend missed entries are created. The entries are created as Approved statue by default. If there is any existing updates is selected, it will update.

## 4.3 Upload attendance missed entries

Download the template as indicated in the screen below. Then upload the updated excel to mass create the attendance missed entries.

<img width="1307" alt="image" src="https://github.com/user-attachments/assets/eb93cd8c-d2c1-4a1c-870b-cd11efc63bee" />

Before upload the excel, make sure the following columns are filled in properly and do not change the columns order:
* Employee code
* Attend date
* In time
* Out time
  
The "Atten missed entry no.", "Appl Date", "WorkShift" etc. fields will be populated automatically, you do not need to populate in the template. Other fields like Name, Designation, Operating location etc. will be displayed from Employee Profile, hence, no need to update. 


# 5.0 Attendance log - exceptions only
As an individual employee can be configured to be Exception-only log especially where this is no attendance machine installed, in order to reduce the manual update of attendance workload, this option helps only updating the exceptions i.e. late, absent only.

There are two tabs in the screen:

### Tab 1: Employee attendance

When you select the attendance date, company, and operating location, the details of employee attendance with default “present” data is loaded automatically. The employees loaded are having “AttenTrackType” = "Exception only”.

Select one of multiple employees by clicking the check box and click appropriate button to update as absent, revert from absent to present or update attendance time. Before you select any, those action buttons are inactive.

<img width="1790" alt="image" src="https://github.com/user-attachments/assets/fff8e28e-0241-432c-9237-75f4edcc574a" />

### Tab 2: Attendance exceptions (Changes only) display
 

This tab shows all changes made for the date and location which is logged automatically when you make any changes in Tab 1.

<img width="1794" alt="image" src="https://github.com/user-attachments/assets/5223082a-2439-49a2-928b-6447efc868ef" />


### Note that:
1. Create only one document for specific operating location, company and date.
1. employees who are entitled for the overtime, those employees' should have either machine driven attendance log or entry is done manually by any designated user in order to calculate the overtime hours automatically.


# 6.0 Attend log -Manual entry
This option is to update attendance on daily basis especially when're there is no attendance machine active but you need to daily attendance. The transaction is to be used by HR or administration team. It is designed to be used on daily basis for multiple employees.

<img width="1423" alt="image" src="https://github.com/user-attachments/assets/8c9c098a-ada9-488f-80db-9c4cec7e9fd3">


There are events when attendance log may need manual entry or some group of employees may not have access to automated logs. Therefore, in order to update the system this manual option is available. There are two different options that can be used -

1. Create one by one employee/day
2. Generate mass-entries - multiple employees with a range of dates

### 6.1 Create manual entry - one by one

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

### 6.2 Generate mass entries from a range of dates

Simple and easy steps:
- Select the date range and type of updates e.g. check-in or check-out or both and respective buffer times
- Click the "select employee" button and select employees

<img width="1335" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/021f4d31-07cb-489a-b45b-ba3d624c40c5">


You will see all the records have been generated 



# 8.0 Work calendar
The HR admin user(s) should create work calendar for the upcoming months) or for the full year with a very simple steps or this can be scheduled as background job in Quartz module.

The Work Calendar is maintained only for those employees who has "Schedule work calendar" active in employee profile.

Here is a simple two steps process
### 8.1 Employee Schedule Assignment and Work Calendar Update 
### 8.2 Generate and Maintain the Work Calendar

Select the "Workshift" view or "Day type" view. Then select the year and month to display 1 full-month's data:

## 8.1 Employee Schedule Assignment and Work Calendar Update

Make all related changes in the following screen:

#### Attendance > Empl Schedule Data Change

Select the employee and click the button related to the data you want to change.

<img width="1264" alt="image" src="https://github.com/user-attachments/assets/03ac043b-9731-4f26-b822-ed96d99fa86c" />


Once saved, this change will save data in two different places in the database:
* Employee Profile
* Empl Schedule Assignment

## Overview

Employee attendance is calculated using historical schedule data stored in `EmplScheduleAssignment`.

The schedule assignment history is used by the work calendar update procedure to decide which work shift, roster/rotation rule, holiday calendar, and attendance tracking type should apply from a specific effective date.

This design allows attendance to be recalculated correctly when employee schedule settings change over time.

## Main Concepts

### Employee Profile

The Employee Profile stores the current schedule-related values, such as:

- Work Shift
- Work Shift Rotated
- Work Shift Rotate Rule
- Schedule Work Calendar
- Holiday Calendar
- Attendance Tracking Type
- Related effective dates

### Empl Schedule Assignment

`Empl Schedule Assignment` stores the effective-dated schedule history for an employee.

Each row represents a schedule state from `Effective Date From`.

The work calendar update process reads these rows to determine which schedule applies on each duty date.

### Work Calendar

The work calendar stores generated or manually planned daily work calendar rows for employees.

For roster employees, the work calendar may be planned manually by month. In that case, automatic regeneration must be controlled carefully so manual planning is not overwritten unexpectedly.

## Schedule Change Logging

When schedule-related data is changed in Employee Profile, the system writes an entry into `Empl Schedule Assignment`.

Schedule-related fields include:

- Work Shift
- Work Shift Rotated
- Work Shift Rotate Rule
- Schedule Work Calendar
- Work Shift Effective Date
- Holiday Calendar
- Holiday Calendar Effective Date
- Attendance Tracking Type
- Attendance Tracking Type Effective Date

## Effective Date Behavior

### Value Change With Effective Date

If a value changes together with its effective date, the system treats it as a new historical schedule change.

Example:

- Existing work shift: `A`
- Existing effective date: `2026-03-01`
- New work shift: `B`
- New effective date: `2026-04-02`

Result:

- The old row remains for `2026-03-01`
- A new row is created or updated for `2026-04-02`

This preserves schedule history over time.

### Effective Date Only Change

If only the effective date changes and the schedule value does not change, the system treats this as a correction of the effective date.

Example:

- Existing work shift: `B`
- Existing effective date: `2026-04-02`
- New effective date: `2026-04-05`
- Work shift remains `B`

Result:

- The existing assignment row is moved from `2026-04-02` to `2026-04-05`, when possible

This avoids keeping an incorrect historical date when the user is only correcting the effective date.

## Work Calendar Regeneration

The system may regenerate the employee work calendar after schedule changes, but only under controlled conditions.

### Non-Roster Employees

For non-roster employees, the work calendar can be automatically regenerated when schedule changes affect the calendar.

This applies when the employee is not using roster/rotation planning.

The regeneration is:

- Employee-specific
- Started from the affected effective date
- Limited to the employee’s maximum existing work calendar date
- Capped at the current year end
- Blocked if payroll is already ready for payment

### Roster Employees

For roster employees, automatic work calendar regeneration is skipped.

Roster employees are identified by:

- `Work Shift Rotated = true`

Reason:

Roster employees are normally planned by month. Users may manually position the effective date so that one shift ends on a specific weekday and the next shift starts on the following day.

Automatic regeneration could overwrite or disturb this planned monthly roster. Therefore, the system logs the schedule history but does not automatically regenerate the work calendar for roster employees.

Users should apply the work calendar from the work calendar screen after verifying the correct effective date and rotation alignment.

## Switching Between Roster and Non-Roster

### Roster to Non-Roster

When an employee is changed from roster to non-roster:

- The schedule assignment history is updated
- The employee is now treated as non-roster
- The work calendar can be automatically regenerated from the work shift effective date
- Payroll readiness and date range rules still apply

### Non-Roster to Roster

When an employee is changed from non-roster to roster:

- The schedule assignment history is updated
- Automatic work calendar regeneration is skipped
- The roster should be applied from the work calendar screen after the user confirms the effective date and rotation alignment

## Payroll Protection

Before automatic work calendar regeneration, the system checks whether payroll is ready for payment.

If payroll is ready for payment for the affected period, the work calendar update is skipped.

This prevents changes to attendance-related calendar data after payroll has reached a protected stage.

## Work Calendar Date Range

When automatic regeneration is allowed, the system determines the range as follows:

- `dateFrom` = affected effective date
- If the effective date was changed, `dateFrom` = earlier of old effective date and new effective date
- `dateTo` = maximum existing duty date in the employee’s work calendar
- `dateTo` cannot be later than the current year end
- If the employee has no existing work calendar rows, regeneration is skipped
- If `dateTo` is earlier than `dateFrom`, regeneration is skipped

## Recommended User Process

### For Non-Roster Employees

1. Update the work shift or related schedule data.
2. Set the correct effective date.
3. Save the employee profile.
4. The system logs the schedule assignment history.
5. If allowed, the system updates the work calendar automatically.

### For Roster Employees

1. Update the roster/rotation-related schedule data.
2. Set the intended effective date.
3. Save the employee profile.
4. The system logs the schedule assignment history.
5. Open the work calendar screen.
6. Review the monthly roster alignment.
7. Apply or regenerate the work calendar from the work calendar screen when the effective date and rotation alignment are correct.

## Important Notes

- `EmplScheduleAssignment` is not only an audit log. It is used by the attendance work calendar update process.
- Each employee can have only one assignment row for the same effective date.
- If two changes are saved with the same effective date, the existing row for that date is updated.
- To preserve separate historical changes, use distinct effective dates.
- Roster employee calendar generation should be handled from the work calendar screen, not automatically from Employee Profile save


## 8.2 Work Calendar

### 8.2.1 Multiple optional filters to maintain the work calendar easily.

<img width="871" alt="image" src="https://github.com/user-attachments/assets/7eb792c1-06fc-41fd-9496-0e3ee1ca1243" />


* Select work-calendar update category  to default
* Select worksheet or rotated employee
* Select the date range. This can be even for the full year.
* Select Company/ies operating location(s) You may select all

And then save to execute to step 2 below:


## 8.2.2 Process employee work calendar schedule

<img width="1425" alt="image" src="https://github.com/user-attachments/assets/1ce4a6a1-9e01-45d2-ac7e-f86aaff2a02a">

Select the work calendar schedule to be processed and then click on the button "Process". This will generate individual employee's daily work schedule as per the default work-shift defined for the employees by integrating the holiday calendar.


## 8.2.3 Work calendar view

### New employee with "Schedule work calendar"
If any employee is joined in any day of the month as below:

<img width="1600" alt="image" src="https://github.com/user-attachments/assets/6eb32fa7-e596-4b99-9c18-703855ce14ff" />

After joining the employee (submit joining report or update the employment status to Active Employment)

Initially, the work calendar will not show any work schedule for the employee as the default work schedule was generated earlier.

<img width="1600" alt="image" src="https://github.com/user-attachments/assets/66ae87e7-145e-417a-85eb-55d24c7ef660" />

After you override the default work calendar of this employee where the workshit is effective date is 12 Feb 2026, you can expect the work calendar shows the schedule as below:

<img width="1600" alt="image" src="https://github.com/user-attachments/assets/e4177b76-54ce-4b60-bb90-b42db44fada4" />



### 8.2.4 Workshift view
Select employee(s) and then click to update the current workshift to the workshift you select.

<img width="1426" alt="image" src="https://github.com/user-attachments/assets/69da2c68-427d-4fb7-ab4b-38ed5109b1b6">

### 8.2.5 Weekend view
Select employee(s) and then click to update the current work-day or weekend to the day type you select.

<img width="1425" alt="image" src="https://github.com/user-attachments/assets/107991fa-064d-446c-a535-a0fb63d52001">



# 9.0 Daily attendance summary

This process summarizes the employees daily attendance for the date range selected. This transaction is generally used by the HR users.

Step 1: Integrate attendance log and Empl work schedule data
Select the company for which you want to integrate the machine log data and the employee work calendar data. Click the button as indicated below.
<img width="1788" alt="image" src="https://github.com/user-attachments/assets/2dad3020-ec99-41d3-b212-28bd53834566">

Generally you import once fro the whole company selected (all operating location of the company when you keep the operating location blank). If you have any changes in other attendance related data, you just use the calculation button.


Step 2: Calculate attendance summary
Select the operating location (Company and date range already selected in above step 1) and then click the Calc button as indicated.
<img width="1785" alt="image" src="https://github.com/user-attachments/assets/e5d8897f-16cf-4145-872d-e33ba065298c">


The above actions will calculate the attendance summary following the company's attendance policy and respectiove emplopyees attendance log data, outstation duty, Work away office, leave, holidays, weekend etc.

When you want to display pre-calculated attendance summary, select the company, operating location and date range, then click on the refresh button as indicated below:


<img width="1790" alt="image" src="https://github.com/user-attachments/assets/e733596e-3530-41bd-ae89-ceb4ce99c261">

You can select specific employee to display the employee's attendance summary.


## 9.1 Attendance of suspended employees
The attendance of suspended employees is governed by the suspension decision that defines whether attendance is required or not as described in [here in organization module](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#70-suspension)

Attendance summary automatically considers the respective suspension decisions of the employee for the effective date which is applied both in 
attendance summary and payroll as applicable.

# 10 Overtime
## 10.1 Overtime schedule

Overtime schedule has Many different usage e.g. Inform employees concerned, Control who's needed for the specific duration so that employees can manage personal time schedule too. Also the overtime hours is also controlling. 

<img width="1355" alt="image" src="https://github.com/user-attachments/assets/44aa1f75-dc3e-4caf-b2f4-85a32b6322d9">


Steps:
* Select company and Operating location
* Work start date specifies when the workshift starts e.g. 
     * employees work starts at 9:00 AM 
     * Shift starts at 10:00 pm and ends at 6:00 AM next day.

## 10.2 Over schedule and overtime

If you want to keep strict control on overtime which is only allowed when the overtime is "scheduled" then check the following option in "Payroll Rule":

<img width="1296" alt="image" src="https://github.com/user-attachments/assets/66a4a6ea-6d51-4c5c-b9ea-1fbfcdb6c6ea" />


## 10.3 Overtime Calculation method
You may have one or more calculation methods that can be applicable to different companies or even different employee groups within the company.

## 10.4 Overtime entitlement
This is defined in Employee profile, identifying whether the employee is entitled for the overtime allowance based on the overtime hours worked.

<img width="894" alt="image" src="https://github.com/user-attachments/assets/e4f41be6-686d-420a-9d50-07b92116bd81" />



## 10.5 Overtime Allowance Rate
Like many other allowance rates, you have to create one-allowance rate for overtime. 
<img width="1300" alt="image" src="https://github.com/user-attachments/assets/f5b3072b-23ac-4474-8c04-dc8212612f87" />

## 10.6 Allowance for overtime
The allowance you create for the overtime, the Mgt Strategy should be as indicated below:
<img width="1487" alt="image" src="https://github.com/user-attachments/assets/f2510e72-b96b-456e-9382-68a73796f443" />


# 11. Late notifications
This option is to notify supervisor when any employee is late more than 7 days in a month.
Here is the screen showing the notifications -

<img width="1762" alt="image" src="https://github.com/user-attachments/assets/5a7b02fe-c2b5-45d1-b376-47bd51f36f04">

you can select the notification and click "read" button to display the details of late for individual employees.


# 12.0 Special holiday declared

Sometimes the local authority declares specific day(s) as holiday e.g. Local election, natural calamity etc. If the day is declared public holiday for the country as applicable to every year in future then that day can be maintained in holiday calendars. However, if it is applicable to the current year/date for the country or any specific operating locations, then this option should be used.

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/8e9d0b4f-865a-4466-be8c-61e87ad9c482">

Prerequisite: Before you use this option, create respective "Holiday".

After the special holiday is created,  post from list screen. This process will automatically update all related employees's work calendar and attendance summary for the day. 

<img width="1788" alt="image" src="https://github.com/user-attachments/assets/ad81fcc0-7998-4ff2-95e1-2e4a73e56387">


# 13.0 Workshift time override

Sometimes, you may need to change the workshift time temporarily for a certain period, e.g. during ramadan, the shift working time is generally reduced. In order to avoid mass maintenance, you can use this option.

<img width="2048" alt="image" src="https://github.com/user-attachments/assets/32346072-5f8f-49e4-a03b-fc1cde0db97a">

## Steps
Very simple steps -
1. Just click on the "Load work shift" button to let all the work shifts loaded automatically. remove if any workshift is not relevant for this change
1. Select respective Work shift and edit the new time and rules.
1. Update
1. Calculate attendance summary daily to reflect the new shift time of each related employees and Attendance dates.


Once this is approved, it it is ready to update the attendance summary in your attendance module for the period . 

<img width="1765" alt="image" src="https://github.com/user-attachments/assets/0c28be0e-2f10-4e11-9ac7-477face832d2">


# 14 Declare Working day and Swap Weekend
This option can be used when the company declares specific weekend as working day in order to carry that day forward and use specific date as holiday. This is done by HR centrally and applicable to all employees.

### Working day declared
This date is going to be the declared working day when approved.

<img width="1331" alt="image" src="https://github.com/user-attachments/assets/4d4881fc-7cfb-49fd-9efe-7f7667004b92" />


### Weekend "in-lieu-of":
By default it is checked to be "in-lieu-of" i.e. a working day is declared by replacing it with a corresponding day off on any other working day as below:

<img width="1209" alt="image" src="https://github.com/user-attachments/assets/43e5e03f-c730-4ffd-a091-fd4c1ddf86b2" />


However, you also have option not to declare the corresponding working day as week-end to compensate if you do not select the option (uncheck: in-lieu-of):

<img width="1210" alt="image" src="https://github.com/user-attachments/assets/706b11f8-98f7-4a9a-9c9e-1d35b5561ea7" />


### Whole Company or selected Operating location:
By default this will be applicable to all employees of the company selected.

<img width="1208" alt="image" src="https://github.com/user-attachments/assets/f86f82a5-3b51-40ea-8b51-2573b4aae0b0" />


However, if it is applicable to any particular operating location, select the option accordingly:

<img width="1211" alt="image" src="https://github.com/user-attachments/assets/8fc4bde9-c5ad-4c70-a4d4-ef912c33a5b3" />


### Reflection:
When this is approved, it is automatically posted to:
1. Empl work calendar - where the employee has work schedule activated followed by attendance summary
2. Daily attendance summary - for all other employees

If the attendance summary is processed later that is covering the respective date, the system will automatically include it for necessary reflection as working day and weekend.

### Precaution
If any employee has any leave application (approved) on the declared weekend which was previously a working day, the employee has to change (withdraw) the day from leave through current process.
  

# CONFIGURATION AND MASTER DATA

# 20 Holiday and Holiday calendar

## 20.1 Holiday
Create the list of holidays typically available whether this can be applicable to all or some calendars.

<img width="1423" alt="image" src="https://github.com/user-attachments/assets/94953ac5-6c20-4719-8c48-f8026f3bcf0c">

There are two different kinds of holidays - 

* Fixed date
* Floating date

## 20.2 Holiday calendar
With choice of holidays a holiday calendar can be created.

<img width="1424" alt="image" src="https://github.com/user-attachments/assets/102abc7e-3df1-4e8d-bd52-809d6c2625f3">

## 20.3 Holiday calendar detail
This is generated from the list of holidays and weekends from the holiday calendar for the leave year.

Select the respective holiday calendar and click on build button to build the holiday calendar detail.

<img width="1794" alt="image" src="https://github.com/user-attachments/assets/7c66cdc6-a3a6-42ba-adc6-3c9f4108de6a">

View of Holiday calendar detail:
 
<img width="1795" alt="image" src="https://github.com/user-attachments/assets/e3611025-a563-478d-a00d-f2fcdf15b569">


# 21.0 Workshift and rotation

## 21.1 Workshift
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
| Count holiday we in absence | When checked, if the employees related to the work shift has any absence having week-end within, then those weekend/holidays are to be considered as absent too. If not checked, then weekend/holiday between absent days are not to be counted as part of absent days |


## 21.2 Flexi-hour
When a shift's Flexi-hour field is checked, this indicates the attendance is flexible i.e. In-time and exit-time is not strict. If the total working hours of the employee meets the today working hours defined in the work-shift then the employee is considered not late.

However, if the employee comes to office before the official start time of the work shift then the shift start time will be the start time of the day for the employee.

## 21.3 Work shift rotate rule

When employees has roster of worksheet following a route rules. 
<img width="1424" alt="image" src="https://github.com/user-attachments/assets/7511ef86-8154-4238-a6f9-d30ef6b54296">

The work shift is changed after completing the days mentioned.

# 22.0 Attendance tracking and configuration

## 22.1 Attend tracking options
Attendance can have three different option to be chosen from for an employee i.e.

<img width="624" alt="image" src="https://github.com/user-attachments/assets/9045a54f-e115-4edd-91eb-ad45d1913cb7">

### 22.1.1 Not monitored
When an employee is assigned with this type of tracking, irrespective of type of attendance in place, the attendance of the respective employees is not going to impact salary or leave entitlements. Senior management can be employees under this employee category.

### 22.1.2 Standard monitored
When this attendance monitoring type is assigned, the employee's salary or leave days can be penalized through setting up additional rules.

### 22.1.3 Manual entry exception only
This type is also within the scope of monitoring attendance but used only when there is no automated attendance implemented. In such case, only late in/out would be fine. However, when the employee is entitled to overtime, attendance entry with in/out time will be required as the overtime hours is calculated automatically from the attendance log.

## 22.2 Attend tracking type at Operating location
The attend tracking type linked to operating location. But of course it is only used at employee level. When you created an employee, the attenTrackingType is automatically copied into employee profile level.

Go to Attend Config to maintain at Operating location level (Master data > Leave & attendance > Attend config):

<img width="1767" alt="image" src="https://github.com/user-attachments/assets/91510227-7d7f-4acc-8129-9f539819f92f">

## 22.3 Maintenance at employee level

<img width="1764" alt="image" src="https://github.com/user-attachments/assets/963b9986-0926-4c7a-b791-d021787f5fa5">

## 22.4 Attendance Tracking type and Attendance summary
When the selected option is Manual Attendance Exception only, at the time of processing the daily attendance summary, the system considers every working day "Present" unless otherwise manually entered.


# 24.0 Late and absent penalty
Define the late and absent penalty (or no penalty) at the employee category & employee group level:

<img width="1788" alt="image" src="https://github.com/user-attachments/assets/6990e247-250b-41d2-9780-0115c23582a2">


## 24.1 Late penalty
You can define one or many different late penalty rules that can be applicable to different employees.
The company may have no late penalty or the late penalty can be defined as deducting leave days entitled and/or deduction of salary. The late penalty rules defined here are used in configuring different [employee categories](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#employee-category) that can be different from company to company and employee category by category.

### 24.1.1 Late penalty rule
In Late penalty profiles, you can define the rule related to "max penalty-free" late days in a month and define the rules related to additional late days e.g. deduction of different kinds of leaves, or even define deduction of salary. When configured, all these rules are followed by the system in calculating penalties as well and exceptions can also be accommodated e.g. waiving an employee from such automation.

<img width="1421" alt="image" src="https://github.com/user-attachments/assets/e470e8bf-6744-42d4-8620-8b8844e02936">

### 24.1.2 Late penalty calculation
User definable calculation method

## 24.2 Absent penalty
Define penalty, if any, for any days absent without a proper leave taken.

### 24.2.1 Rule and calculation method

<img width="1406" alt="image" src="https://github.com/user-attachments/assets/096cf668-de3a-4104-94cf-83476683ee58">

### 24.2.2 Calculation method
User definable calculation method for late or absent

<img width="1745" alt="image" src="https://github.com/user-attachments/assets/1d105910-e2fb-4930-a937-dc5c556a5320">



# 25.0 Overtime


## 25.1 Overtime plan use config
If you want to use overtime plan option, first step to configure overtime plan is to check the option in the Payroll rule.

<img width="1801" alt="image" src="https://github.com/user-attachments/assets/c1ecfb2a-f3f5-41f3-8c38-d4e1eae927ca">

## 25.2 Overtime entitlements
You can maintain the list of employees who are entitlement for the overtime. (Master data > Payroll > Overtime entitlements)

<img width="2044" alt="image" src="https://github.com/user-attachments/assets/1a0d874c-2bd4-491f-ab01-73427cb4dcb0">

When you select one or more rows, A couple of buttons will appear to choose action from to add or remove from overtime entitlements.

## 25.4 Overtime Schedule (plan)
From Attendance module Select Overtime schedule and create the overtime schedule for the day and operating location. When you click on the "Select employee" button, the popup window will display only those employees who are entitled for the overtime.

<img width="1790" alt="image" src="https://github.com/user-attachments/assets/8c04b458-a4f9-49aa-8525-2e10289d2e26">


## 25.5 Overtime plan hours in attendance summary

When you have done the above config and plan, the system will automatically gather the overtime hours plan as per the Overtime schedule.

<img width="1794" alt="image" src="https://github.com/user-attachments/assets/c52102fb-c7be-468e-9fb1-375afe112e88">

## 25.6 Overtime Rounding rule

OT rounding rule help managing different rules for rounding up/down of overtime hours. When creating the OT rounding rule, make sure it starts from 0 60 minutes.

<img width="1026" alt="image" src="https://github.com/user-attachments/assets/0bbeec7f-cc9e-40ae-bbd7-750cfae91379" />

The OT rounding rule is selected from Workshifts to be effective and of course overtime is only calculated when the employee is entitled to get overtime which is defined at the employee profile level.


## 25.7 Overtime in Payroll
If you manage the overtime schedule, employees and overtime hours will be controlled through the overtime schedule i.e. only those employees who are included in the overtime schedule will be allowed to get overtime for the maximum hours scheduled for that date.

# 26.0 Late notification config.
For executing the late notification, the system admin has access to schedule background job (cron job).

## 26.1 Cron job

<img width="1421" alt="image" src="https://github.com/user-attachments/assets/973f30a2-521d-4b99-9646-eb81b79ec584">

0 0 0 10 * ?

This expression breaks down as follows:

    0 (Seconds) – The job will fire at the start of the minute.
    0 (Minutes) – The job will fire at the start of the hour.
    0 (Hours) – The job will fire at midnight.
    10 (Day of the month) – The job will fire on the 10th day of the month.
    * (Month) – The job will fire every month.
    ? (Day of the week) – No specific day of the week is specified (it’s handled by the day of the month field).

This expression will ensure the job fires at midnight on the 10th of every month.

## 26.1 Report for the late attendance
Ensure a report with system code "ATTEN_LATE_NOTIF_EMAIL_MANAGER" exists. This report (letter) will be attached to the email to the respective supervisor.


