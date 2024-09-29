
# 1.0 Leave application
The employees can submit their own leave application through the self-service menu. If there are some employees who don't have access to a computer or smartphone, the HR team can process leave entry too.

<img width="1634" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/51e0fa19-2791-461a-aff8-21272d0c527b">

## 1.1 Leave adjustments

Leave days can be adjusted through this transaction for very exceptional cases. 

<img width="1380" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/d1e947b3-2df7-4f99-8332-c3a600062bd0">
<br/>
<br/>
Note that, the leave types will be available for selection only those leave types that are marked to be "adjustable" as explained in [leave types and rules configuration](https://github.com/inteacc/hrishelp/wiki/Leave-and-attendance/_edit#leave-profile-and-rules-configuration) as you see in the image below:

<img width="1487" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/bd6d7d80-1be5-49a0-aa88-fc2075ca68e1">


# 2.0 Outstation duty application
Like live applications, employees can submit applications for working outside the usual location of the organization. Once approved, the daily attendance summary reflects on duty for the employee(s).



# 10.0 Master data

## 10.1 Leave type
The leave profile allows you to define various types of leaves applicable in your organization, such as vacation leave, sick leave, maternity/paternity leave, and more. 
<img width="691" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/f34e6991-86bb-4a42-a303-fb3a4de4b3fc">


## 10.2 Leave profile and rules configuration
Within the leave profile, each leave type can have specific rules and settings associated with it.
Each employee is assigned a leave profile in the employee profile.

<img width="1794" alt="image" src="https://github.com/user-attachments/assets/6217aa25-1f54-41ac-95df-bbbfb8566b1b">

### 10.2.1 Auto-select leave wop (without pay)
When you check this option in the Leave profile, this will open up the following option for the respective employees with this leave profile:

* When the number of days selected in the leave application, if it exceeds the respective leave type's number of days balance (e.g. Sick leave) then the system will automatically create a new line in the leave app Lines with the available days balance of the Annual leave.
* If the available annual leave balance is not sufficient to the leave date range selected, then after exhausting the annual leave, the remaining days are then turned into leave without pay by automatically adding a 3rd row in the leave app type table. 

### 10.2.2 Leave profile lines
As you may have noticed in the screenshot above, one leave profile generally holds many leave types and you can configure each leave type for the leave profile. If the leave policy varies from one group of employees to a different group, you may consider more than one leave profile to fit different requirements.

To Create or modify the details configuration of a leave type, click on the create or edit button that will bring the following screen to maintain the leave type within the leave profile.

<img width="1334" alt="image" src="https://github.com/user-attachments/assets/fef53d8e-39e5-41ac-b020-604f8ddcd6d8">


Select the leave type and the characteristics of the leave type you want to configure with.
Here, let's discuss what those fields mean.


| #   | Feature                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|-----|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 01  | **Limit varies by service length**           | If you select this option you will notice a table appeared in the bottom area of the screen and will go away if unselected. When checked, select different scales of service length and related leave days. If selected, the system will automatically calculate the leave days entitled based on this config and the service length of the employee.                                                                                                                                                                                                                                                                                        |
| 02  | **Leave entitlement period**                   | * Yearly: the day's calculation is based on a fixed number or days of a scaled number of days as the case may be. <br/> * Job tenure: fixed for the lifetime of employment in the company. Any days used earlier are deducted from the entitlement of the employee. <br/> * Depends on events: The leave is entitled only when any predefined events occur. If this option is checked, the #3, 4 & 5 will be relevant in defining the leave entitlement days limit and dependency.                                                                                                                                                          |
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
| 14  | **Prorate first-year entitlement**         | Allows pro-rating the first year's entitlement based on the hire date.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 15  | **Min job length month**                   | Minimum job length in months required to qualify for leave.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 16  | **Min job length app day**                 | Minimum number of days of job length required for leave application.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 17  | **Number of days per period**              | Number of days entitled for leave, if not defined in the table.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 18  | **Encash in employees**                    | If checked, this will allow encashment of the leave balance.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 19  | **Encash in final settlement**             | If checked, this will allow the system to automatically calculate encashment of the leave days balance.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 20  | **Leave entitlement adjustable**           | This will allow the authorized person to adjust the entitlement days as a special case. The leave types defined as adjustable are available for selection in the leave adjustment screen.                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 21  | **Leave availability**                     | This option indicates when the leave days are available to use.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     
|
| 22  | **Update leave bal ch holiday cal**       | When checked, if any employee transferred from 5 days a week to 6 days a week or the opposite, the system will recalculate the leave due days of the respective employees.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |


# 10.3 EVENT BASED LEAVE


<img width="1204" alt="image" src="https://github.com/user-attachments/assets/9b4ffcd5-9a51-40e1-96e8-202f6e96cae9">

When the Leave Profile is defined as "Depends on event" for the option "Leave entitle type", the key fields for the leave type are as follows:

## Event limit applicable
Each event has a limit on max number of leave days entitled

## Days valid from the event date
The number of days after the event date the leave entitlement has expired. 

## Intermittent
If the employee can apply several applications for the same event. However, the event limit will still be applicable. The system will calculate the past leave days taken if any and compare with the leave days entitled.

## Min days per schedule
When You choose intermittent leave type, use this option if there is any minimum number of days of leave taken

## Max number of events
The maximum number of events per leave year entitled for leave days.


# EVENT BASED LEAVE APPLICATION
When the employees apply for the event-based leave application, the event date will be a mandatory field on the screen.

<img width="1780" alt="image" src="https://github.com/user-attachments/assets/0f9a58b2-442e-4490-aa4e-7e606fef3770">


## Eligibility

Option to make any leave type eligible by all employees or selected employee category.
<img width="1330" alt="image" src="https://github.com/user-attachments/assets/2023d553-e4db-4869-bc0e-ee794c484b95">

If you select the eligibility to selected employee category, a table to maintain eligibility will appear like as follows where you can maintain the eligible employee category and min job-lengh in month rules. if there is no required min job length, put 0.

<img width="1333" alt="image" src="https://github.com/user-attachments/assets/4d3bd7eb-3a5b-4e6e-869e-5b82205ccc14">


