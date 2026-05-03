# USER JOURNEY

# 1.0 Leave application
The employees can submit their own leave application through the self-service menu. If there are some employees who don't have access to a computer or smartphone, the HR team can process leave entry too.

<img width="1634" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/51e0fa19-2791-461a-aff8-21272d0c527b">

When the leave application is created, the current leave balance of the employee is displayed. As there are two major category of leave types in terms of entitlement calculation method, the balance of leave type that depends on event is displayed based on the entilements and the event date selected.

<img width="1601" alt="image" src="https://github.com/user-attachments/assets/26a8125e-0af7-4027-a755-f9c3057843af" />

If the application is first time for the specific event date, the full entitlement of the leave type (leave profile line) is displayed. On the other hand if the application is created as additional application of the same event date of the leave type, then it will show the remaining balance after deducting the previously applied leave days for the same event date as follows:

<img width="1606" alt="image" src="https://github.com/user-attachments/assets/bf339605-ee48-4172-ac6e-f495ed348443" />
 

## 1.1 Leave entitlement adjustments

Leave days can be adjusted through this transaction for very exceptional cases. 

<img width="1380" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/d1e947b3-2df7-4f99-8332-c3a600062bd0">
<br/>
<br/>
Note that, the leave types will be available for selection only those leave types that are marked to be "adjustable" as explained in [leave types and rules configuration](https://github.com/inteacc/hrishelp/wiki/Leave-and-attendance/_edit#leave-profile-and-rules-configuration) as you see in the image below:

<img width="1487" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/bd6d7d80-1be5-49a0-aa88-fc2075ca68e1">

# 2.0 Leave withdrawal
An approved Leave can be withdrawn by the employee. In order to withdraw a leave application fully or partially, go to the leave applications list screen, select the specific leave application and hit on the "withdraw" button to get started -

<img width="1790" alt="image" src="https://github.com/user-attachments/assets/5569d669-3608-49d1-8216-8a01260d8ce7">

After you confirm withdrawal, the system will open the reversal application loaded with the original leave application you selected from list screen to be reversed after confirmation.

<img width="1785" alt="image" src="https://github.com/user-attachments/assets/9f28a825-ed4b-4ed5-978c-8745672beeea">

Then go to the Tab "Leave days" and remove any days that you don't want to reverse.
<img width="1820" alt="image" src="https://github.com/user-attachments/assets/0ca6bf41-8869-472d-9a02-0b30c4871713">

This means, what you leave in the reversal document will be reversed.

The reversal will require approval through the workflow relevant. Once approved, the leave balance days will be updated accordingly.


# 3.0 Leave approval process
When electronic workflow is activated, approval is done within the builtin workflow process as described in the [workflow process here.](https://github.com/inteacc/hrishelp/wiki/Workflow-management#4-approvers-screen-and-approvalrejection)

# 4.0 Pregnancy health notification

Employees has option to notify manager through Pregnancy health notification within the self-service menu.

<img width="1552" alt="image" src="https://github.com/user-attachments/assets/072b9701-2d04-4271-b454-af27f97a0bd5">

When saved, an email is automatically generated and sent to the supervisor's (Manager) company email account if any.


# 5.0 Leave plan
Employees can plan their leave and share it with the supervisor. The respective supervisor will have visibility of the actual leave days and plan on the same intuitive calendar view.

## 5.1 Leave plan

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/061c3a49-c5b1-4a18-851d-aaa71b5bba6a">


## 5.2 Leave calendar view

<img width="2047" alt="image" src="https://github.com/user-attachments/assets/da4a81e8-f2aa-4255-87b5-5b170a36e9a8">

# 6.0 Leave adjustment

Generally employees are expected to apply and have the leave application approved before starting the leave of absence. And those leave which are in unpredictable in nature e.g. accidental, should be regularized as soon as possible. If such unpredictable absence is long respective HR should be notified and HR should initiate such leave to prevent from deduction of annual leave or leave without pay resulting deduction from salary.

However, in exceptional cases, the deduction of annual leave or deduction of salary can be reversed by leave adjustment as described in this process.

This transaction has to be processed by HR or leave administrator of the company on behalf of the employee and company.

Menu path: LEAVE MANAGEMENT > Leave adjustment

<img width="1790" alt="image" src="https://github.com/user-attachments/assets/2b99436e-f421-44ad-8b15-d0cc92328e6c">

### STEPS:
1. Select employee profile, the system will automatically load current and last leave year's all related summary of absence, days deducted with annual leave, days deducted with leave without pay (salary is deducted).
1. Select the rows for which the adjustment to be made
1. Click the button "Update" (on top of the table in the bottom of the screen).

The system will automatically summarize the days into annual leave (earned) and leave without pay leave profile with summary by leave year (when more than one leave year related).

<img width="1789" alt="image" src="https://github.com/user-attachments/assets/579e2f11-7c15-451d-a552-2ae89ebde2ea">

The system will also update the new days and keep the new leave profile line filed empty. Now, select the line and click "Edit" button. A pop-up will appear where select the leave profile line to be adjusted with.

Once updated, saved.

When the leave adjustment is approved the following actions will be executed by the system automatically:

### LEAVE
* Adjust those days with the year related (e.g. previous year)
* Update the carry-forward days of the previous year
* Update new leave for the current year
* Update current year leave balance

### PAYROLL
* Calculate the reversal of salary deducted against absence
* Apply to next payroll being processed as arrears salary


# 7.0 Leave balance
Leave balance can be accessed from both Employee self-service and HR leave admin menu.

## 7.1. Leave balance - all excluding event based

<img width="2046" alt="image" src="https://github.com/user-attachments/assets/dd29f994-c5eb-4b4e-83da-dc4c0174c952">


## 7.2 Leave balance - event based leave

The leave balance is displayed by Leave type and event i.e. if any employee has more than one event for the same leave type then it will be that many lines where each line will have respective info like event date, entitlement days, leave used etc.

<img width="1789" alt="image" src="https://github.com/user-attachments/assets/0d1d68c9-e955-42f5-841c-22843acf6c3a">

Here is details of each column above:

| **Column**              | **Description**                                                                                                                                                                                                                 |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Employee Profile**     | Represents the employee's unique identifier and name. Example: `00000012 Morton`.                                                                                                                                            |
| **Leave Profile Line**   | Specifies the type of leave associated with the employee. Example: `PL Paternity Leave` (indicating Paternity Leave).                                                                                                        |
| **Event Date**           | The start date or reference date for the leave event. Example: `18/09/2024`.                                                                                                                                                 |
| **Entitlement Days**     | The total number of leave days the employee is entitled to for this leave type. Example: `30`.                                                                                                                               |
| **Leave Days Used**      | The number of leave days the employee has already used. Example: `0`.                                                                                                                                                        |
| **In Process Days**      | The number of leave days currently in process or under review for approval. Example: `5`.                                                                                                                                    |
| **Approved Days**        | The number of leave days approved but not yet used (leave dates are not over based on the current date). When any date is over, the day is added to **"Leave Days Used"**, and **"Approved Days"** is reduced automatically. |
| **Lapsed Days**          | The number of leave days that have lapsed or expired without being used. Example: `0`.                                                                                                                                       |
| **Balance Days**         | The days the employee can still apply for, which are within the entitlement and must be used before the leave expiry date. Example: `30`.                                                                                   |
| **Leave Expiry Date**    | Calculated based on the event date and the validity days as per the respective leave rules. Example: `17/03/2025`.                                                                                                           |





# CONFIGURATION AND MASTER DATA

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



# 10.0 Master data

## 10.1 Leave type
The leave profile allows you to define various types of leaves applicable in your organization, such as vacation leave, sick leave, maternity/paternity leave, and more. 
<img width="691" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/f34e6991-86bb-4a42-a303-fb3a4de4b3fc">


## 10.2 Leave profile and rules configuration
Within the leave profile, each leave type can have specific rules and settings associated with it.
Each employee is assigned a leave profile in the employee profile.

<img width="1425" alt="image" src="https://github.com/user-attachments/assets/ffcc8410-5ecc-4575-8bcd-953b7dd2f073">


### 10.2.1 Auto-select leave wop (without pay)
When you check this option in the Leave profile, this will open up the following option for the respective employees with this leave profile:


### 10.2.2 Default earned leave
This field is used to define the "earned leave" type that will be used to deduct leave days when relevant without asking a leave type in the leave application process where the option "Auto-select leave wop" is activated.

### 10.2.3 Default leave without pay
This field is used to define the "leave without pay" type that will be used to deduct leave days when relevant without asking a leave type  in the leave application process where the option "Auto-select leave wop" is activated.


* When the number of days selected in the leave application, if it exceeds the respective leave type's number of days balance (e.g. Sick leave) then the system will automatically create a new line in the leave app Lines with the available days balance of the Annual leave.
* If the available annual leave balance is not sufficient to the leave date range selected, then after exhausting the annual leave, the remaining days are then turned into leave without pay by automatically adding a 3rd row in the leave app type table. 

#### Notice: 
When you create new Leave profile, un-select auto-select leave wop irrespective of your policy and do not update the "Default earn leave" and "default leave without pay". You save the leave profile and come back (edit) to update those fields. 


### 10.2.4 Leave profile lines
As you may have noticed in the screenshot above, one leave profile generally holds many leave types and you can configure each leave type for the leave profile. If the leave policy varies from one group of employees to a different group, you may consider more than one leave profile to fit different requirements.

To Create or modify the details configuration of a leave type, click on the create or edit button that will bring the following screen to maintain the leave type within the leave profile.

<img width="804" alt="image" src="https://github.com/user-attachments/assets/f26d3784-db60-47fe-ae4f-301ca5de8ba8" />



Select the leave type and the characteristics of the leave type you want to configure with.
Here, let's discuss what those fields mean.


| #   | Feature                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|-----|------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 01  | **Limit varies by service length**       | If you select this option, a table will appear in the bottom area of the screen and will go away if unselected. When checked, you can select different scales of service length and related leave days. The system will automatically calculate the leave days entitled based on this config and the service length of the employee.                                                                                                                                                                                                                                                                        |
| 02  | **Leave entitlement period**             | * Yearly: The day's calculation is based on a fixed number or scaled number of days.<br/> * Job tenure: Fixed for the lifetime of employment in the company. Any days used earlier are deducted from the employee's entitlement.<br/> * Depends on events: The leave is entitled only when predefined events occur. If this option is checked, features #03, #04 & #05 will be relevant in defining the leave entitlement days, limit, and dependency.                                                                                                                                                         |
| 03  | **Eligibility type**                     | * All employees: All employees will be eligible.<br/> * Selected employee category: Only selected employee categories are entitled for the leave. This option has additional criteria "Min contract months". This applies to employees with employment type as contractual. The default value is 0. When the value is more than 0, employees with a contract period below the defined months will not be able to apply for the leave.                                                                                                                                                             |
| 04  | **Event limit type**                     | The options are:<br/> * Max days: Maximum number of days entitled for each event.<br/> * At actual: This option will prompt for the date-range of the event (Event date - End date). Example use case: hospitalization period.                                                                                                                                                                                                                                                                                                                                                                             |
| 05  | **Event limit applicable**               | If checked, this indicates that the leave type is used only when specific events occur. Two additional fields (#05 & #06) will appear to further define the entitlement rules of the leave type.                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 06  | **Event limit**                          | This defines the maximum number of days of leave entitled per such event.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 07  | **Post-event limit type**          | This is applicable to event based leave only. There are 3 options "10 - Not applicable", "20 - Additional days limit" and "30 - Min days in event limit". The usage is explained in this document later                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 08  | **Post-event limit**                     | Defines the days limit when the post-event limit is applicable.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 09  | **Max number of events**                 | This defines the maximum number of events allowed for calculating the entitled number of leave days.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 10  | **Leave without pay**                    | If the leave type is configured by checking this option, the payroll system will automatically deduct the salary for the days taken off by the employee.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 11  | **Can carry forward**                    | This confirms whether the leave type can be carried forward from one year to the next.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 12  | **Limit calc type**                      | Defines how the carry-forward days limit will be calculated.<br/> * Max days - Maximum fixed number of days that the system will automatically carry forward to the next leave year.<br/> * Percentage of balance - A percentage defined in #10 is applied to calculate the max days that can be carried forward.                                                                                                                                                                                                                                                                                                                                 |
| 13  | **Carry forward limit**                  | This field is used for a percentage or fixed days limit as defined in #10 above. It defines the number of days that can be carried forward out of the current year's entitlement.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 14  | **Carry forward overall limit**          | This indicates the overall limit on how many days, from the current and previous years, can be carried forward.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 15  | **Consec days limit applicable**         | If selected, this defines the number of consecutive leave days allowed. If exceeded, deductions may apply. A "consec days limit" field will appear for setting the limit.                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 16  | **Enforcement rules**                    | * Restrict: The system will not allow the applicant to submit the leave application if it exceeds the set limit.<br/> * Enforce document attachment: The leave application system will require attaching a document before submission.<br/> * Confirm document sent: The leave application system will require confirmation that relevant documents have been sent to the appropriate person (e.g., HR).                                                                                                                                                                                                                         |
| 17  | **Count holidays in WE range**           | If checked, any weekend falling within the range of leave applied for will be counted as leave days. If not checked, it will be considered as a regular weekend.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 18  | **Prorate first-year entitlement**       | Allows prorating the first year's entitlement based on the hire date.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 19  | **Min job length month**                 | Minimum job length in months required to qualify for leave.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 20  | **Min job length app day**               | Minimum number of job days required to qualify for leave application.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 21  | **Number of days per period**            | Number of days entitled for leave if not defined in the table.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 22  | **Encash in employees**                  | If checked, this will allow the encashment of the leave balance.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 23  | **Encash in final settlement**           | If checked, this will allow the system to automatically calculate encashment of the leave days balance during final settlement.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 24  | **Leave entitlement adjustable**         | This allows an authorized person to adjust the entitlement days in special cases. Leave types defined as adjustable are available for selection in the leave adjustment screen.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 25  | **Auto approval**                   | When the option is checked, the leave will be approved automatically if the respective employee category/group has this auto-approval option selected in the employee category configuration.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 26  | **Special rule**      | Options are: * None * Compensatory (compensatory leave in lieu of days worked during weekend/holidays * Scale of days earnings - days earned for the number of days worked in special cases.                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 27  | **Compen leave exp duration**      | Use this field to define the maximum number of calendar days for expiry of the weekend/holiday worked to claim the compensatory leave.                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 28  | **Update leave bal ch holiday cal**      | When checked, if an employee transfers from 5 days a week to 6 days a week (or vice versa), the system will recalculate the leave due days for the respective employee.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 29  | **Workflow**      | Select the respective leave type's workflow here when you want the specific leave type will have the spepcific workflow. If you do not select the workflow in this field, the system will use the workflow of the respective category automatically which will be common across all leave types.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |




<h1 data-section-id="7203kd" data-start="254" data-end="316">10.2.4.1 Leave Entitlement Calculation (Entitle Calc Method)</h1>
<hr data-start="318" data-end="321">
<h2 data-section-id="v7scl5" data-start="323" data-end="337">1. Overview</h2>
<p data-start="339" data-end="422">The <strong data-start="343" data-end="371">Leave Entitlement Engine</strong> in the system is controlled by two key parameters:</p>
<ul data-start="424" data-end="572">
<li data-section-id="x6y0vb" data-start="424" data-end="491">
<strong data-start="426" data-end="449">ENTITLE_CALC_METHOD</strong> → Defines <em data-start="460" data-end="466">when</em> entitlement is applied
</li>
<li data-section-id="sm45v7" data-start="492" data-end="572">
<strong data-start="494" data-end="528">LEAVE_ENTITLE_CALC_METHOD_RULE</strong> → Defines <em data-start="539" data-end="544">how</em> entitlement is calculated
</li>
</ul>
<p data-start="574" data-end="634">Together, they form a <strong data-start="596" data-end="633">complete entitlement policy model</strong>.</p>
<hr data-start="636" data-end="639">
<h2 data-section-id="145w99q" data-start="641" data-end="699">2. Entitlement Calculation Method (ENTITLE_CALC_METHOD)</h2>
<h3 data-section-id="a3fmzk" data-start="701" data-end="720">Enum Definition</h3>
<ul data-start="722" data-end="812">
<li data-section-id="1dd17d" data-start="722" data-end="740">
IMMEDIATE (10)
</li>
<li data-section-id="htlfvp" data-start="741" data-end="766">
PRO_RATA_MONTHLY (20)
</li>
<li data-section-id="1p0d1g0" data-start="767" data-end="794">
SWITCH_AFTER_EVENT (30)
</li>
<li data-section-id="k7zs0i" data-start="795" data-end="812">
YEAR_END (40)
</li>
</ul>
<hr data-start="814" data-end="817">
<h3 data-section-id="1glda6y" data-start="819" data-end="841">2.1 IMMEDIATE (10)</h3>
<p data-start="843" data-end="920"><strong data-start="843" data-end="858">Description</strong><br data-start="858" data-end="861">
Full entitlement is granted at the start of the leave year.</p>
<p data-start="922" data-end="934"><strong data-start="922" data-end="934">Behavior</strong></p>
<ul data-start="935" data-end="991">
<li data-section-id="r0jj6u" data-start="935" data-end="970">
No dependency on service length
</li>
<li data-section-id="1hyln4c" data-start="971" data-end="991">
No accrual logic
</li>
</ul>
<p data-start="993" data-end="1021"><strong data-start="993" data-end="1003">Result</strong><br data-start="1003" data-end="1006">
ENTITLED = FULL</p>
<hr data-start="1023" data-end="1026">
<h3 data-section-id="1lx1rph" data-start="1028" data-end="1057">2.2 PRO_RATA_MONTHLY (20)</h3>
<p data-start="1059" data-end="1113"><strong data-start="1059" data-end="1074">Description</strong><br data-start="1074" data-end="1077">
Leave is earned gradually over time.</p>
<p data-start="1115" data-end="1127"><strong data-start="1115" data-end="1127">Behavior</strong></p>
<ul data-start="1128" data-end="1171">
<li data-section-id="7kn3yn" data-start="1128" data-end="1171">
Based on:
<ul data-start="1142" data-end="1171">
<li data-section-id="ex2qaz" data-start="1142" data-end="1152">
Months
</li>
<li data-section-id="1sb87k6" data-start="1155" data-end="1171">
Working days
</li>
</ul>
</li>
</ul>
<p data-start="1173" data-end="1208"><strong data-start="1173" data-end="1183">Result</strong><br data-start="1183" data-end="1186">
ENTITLED = ACCUMULATED</p>
<hr data-start="1210" data-end="1213">
<h3 data-section-id="11hljjl" data-start="1215" data-end="1246">2.3 SWITCH_AFTER_EVENT (30)</h3>
<p data-start="1248" data-end="1315"><strong data-start="1248" data-end="1263">Description</strong><br data-start="1263" data-end="1266">
Entitlement method changes after a defined event.</p>
<p data-start="1317" data-end="1334"><strong data-start="1317" data-end="1334">Switch Timing</strong></p>
<ul data-start="1335" data-end="1401">
<li data-section-id="1xevs4k" data-start="1335" data-end="1366">
AFTER_JOB_CONFIRMATION (10)
</li>
<li data-section-id="1rtjw5z" data-start="1367" data-end="1401">
AFTER_COMPLETING_ONE_YEAR (20)
</li>
</ul>
<p data-start="1403" data-end="1415"><strong data-start="1403" data-end="1415">Behavior</strong></p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Stage | Method
-- | --
Before event | Pro-rata
After event | Full entitlement

</div></div>
<hr data-start="4624" data-end="4627">
<h2 data-section-id="12c704f" data-start="4629" data-end="4675">9. Year-End Processing Behavior (Important)</h2>
<p data-start="4677" data-end="4695">For YEAR_END (40):</p>
<ul data-start="4697" data-end="4901">
<li data-section-id="19fdast" data-start="4697" data-end="4759">
No entitlement is calculated during the current leave year
</li>
<li data-section-id="ywrjjx" data-start="4760" data-end="4827">
Entitlement is calculated at the end of the previous leave year
</li>
<li data-section-id="1s46vjr" data-start="4828" data-end="4901">
The calculated value is stored in:<br data-start="4864" data-end="4867">
DAYS_ENTITLED_AT_PREV_YEAR_END
</li>
</ul>
<p data-start="4903" data-end="4929">During the new leave year:</p>
<p data-start="4931" data-end="5005">ENTITLED = 0<br data-start="4943" data-end="4946">
BALANCE = OPENING + DAYS_ENTITLED_AT_PREV_YEAR_END − USED</p>
<hr data-start="5007" data-end="5010">
<h2 data-section-id="1a3mta2" data-start="5012" data-end="5052">10. Switch Method Behavior (Detailed)</h2>
<p data-start="5054" data-end="5082">For SWITCH_AFTER_EVENT (30):</p>
<ul data-start="5084" data-end="5222">
<li data-section-id="f1wzmp" data-start="5084" data-end="5142">
The system evaluates the switch condition per employee
</li>
<li data-section-id="2k4lw" data-start="5143" data-end="5222">
Switch is triggered based on:
<ul data-start="5177" data-end="5222">
<li data-section-id="3pb0pf" data-start="5177" data-end="5198">
Confirmation date
</li>
<li data-section-id="e3wkic" data-start="5201" data-end="5222">
OR Service length
</li>
</ul>
</li>
</ul>
<h3 data-section-id="1yohfm2" data-start="5224" data-end="5236">Behavior</h3>
<ul data-start="5238" data-end="5323">
<li data-section-id="1mjyn3f" data-start="5238" data-end="5279">
Before switch → Pro-rata rule applies
</li>
<li data-section-id="yp1i38" data-start="5280" data-end="5323">
After switch → Full entitlement applies
</li>
</ul>
<h3 data-section-id="fh0v9c" data-start="5325" data-end="5338">Important</h3>
<ul data-start="5340" data-end="5457">
<li data-section-id="1un9cgv" data-start="5340" data-end="5381">
Switching happens once per leave year
</li>
<li data-section-id="1tm1vt0" data-start="5382" data-end="5457">
System must ensure:
<ul data-start="5406" data-end="5457">
<li data-section-id="r57eat" data-start="5406" data-end="5431">
No double entitlement
</li>
<li data-section-id="oqipjn" data-start="5434" data-end="5457">
No entitlement loss
</li>
</ul>
</li>
</ul>
<hr data-start="5459" data-end="5462">
<h2 data-section-id="1m6m4tj" data-start="5464" data-end="5490">11. System Dependencies</h2>
<p data-start="5492" data-end="5531">The entitlement calculation depends on:</p>
<ul data-start="5533" data-end="5685">
<li data-section-id="1m4ifwc" data-start="5533" data-end="5558">
Employee joining date
</li>
<li data-section-id="3pb0pf" data-start="5559" data-end="5580">
Confirmation date
</li>
<li data-section-id="ov8l0s" data-start="5581" data-end="5609">
Leave year configuration
</li>
<li data-section-id="1ypwgv9" data-start="5610" data-end="5653">
Attendance data (for working days rule)
</li>
<li data-section-id="1mo4rs8" data-start="5654" data-end="5685">
Leave profile configuration
</li>
</ul>
<hr data-start="5687" data-end="5690">
<h2 data-section-id="h3iqcb" data-start="5692" data-end="5720">12. Leave Balance Formula</h2>
<p data-start="5722" data-end="5759">Final leave balance is calculated as:</p>
<p data-start="5761" data-end="5788">BALANCE_DAYS =<br data-start="5775" data-end="5778">
 OPENING</p>
<ul data-start="5789" data-end="5951">
<li data-section-id="12b4bq9" data-start="5789" data-end="5801">
ENTITLED
</li>
<li data-section-id="1yi2wl" data-start="5802" data-end="5836">
DAYS_ENTITLED_AT_PREV_YEAR_END
</li>
<li data-section-id="1mijx5m" data-start="5837" data-end="5951">
ADJUSTMENT<br data-start="5849" data-end="5852">
− LEAVE_APPROVED<br data-start="5868" data-end="5871">
− INPROCESS_DAYS<br data-start="5887" data-end="5890">
− DAYS_ENCASHED<br data-start="5905" data-end="5908">
− LATE_DEDUCT_DAYS<br data-start="5926" data-end="5929">
− ABSENT_DEDUCT_DAYS</li></ul>





### 10.2.5 Auto-reschedule loan

<img width="1202" height="101" alt="image" src="https://github.com/user-attachments/assets/9894bcf2-c435-4893-9302-c972f99b906a" />

When this above option is selected, teh system will automatically reschedule employee's loans.


## 10.3 Event-based leave


Event based leave solely depends on occurrence or non-occurrence of a specific event for which employees may qualify for leave (with/without pay).

<img width="1201" alt="image" src="https://github.com/user-attachments/assets/3911ef9f-8fea-4e0a-880c-18ce6fbc6d73">

Select option from "Leave entitle period" to identify during configuration of leave profiles if the leave is a event-based.

### 10.3.1 Event limit
Number of days limit, which is dependent on the option "event limit type" - Max days or actual. For example, if an employee is hospitalized the actual days may be granted as leave with pay in company policy.

### 10.3.2 Post event limit type

Options:
* 10 - Not applicable
* 20 - Additional days limit
* 30 - Min days in event limit


If 20 or 30 option is selected, the applicant will be prompted with post-event days. 
* Use option 20 when the post event days is allowed in addition to the event days. Use case: Taking leave days after the employee has been released from the hospital. 
* Use option 30 when the post event days is part of event limit but portion of it is enforced to be taken after the event date. Use case, minimum 60 days out of 180 days maternity leave entitled has to be taken after the birth of the child as a mandatory.


## 10.3.2 Days valid from the event date
The number of days after the event date the leave entitlement has expired. 

## 10.3.3 Intermittent
If the employee can apply several applications for the same event. However, the event limit will still be applicable. The system will calculate the past leave days taken if any and compare with the leave days entitled.

## 10.3.4 Min days per schedule
When You choose intermittent leave type, use this option if there is any minimum number of days of leave taken

## 10.3.5 Max number of events
The maximum number of events per leave year entitled for leave days.


# 10.3.6 EVENT BASED LEAVE APPLICATION
When the employees apply for the event-based leave application, the event date will be a mandatory field on the screen.

<img width="1780" alt="image" src="https://github.com/user-attachments/assets/0f9a58b2-442e-4490-aa4e-7e606fef3770">


## Eligibility

Option to make any leave type eligible by all employees or selected employee category.
<img width="1330" alt="image" src="https://github.com/user-attachments/assets/2023d553-e4db-4869-bc0e-ee794c484b95">

If you select the eligibility to selected employee category, a table to maintain eligibility will appear like as follows where you can maintain the eligible employee category and min job-lengh in month rules. if there is no required min job length, put 0.

<img width="1333" alt="image" src="https://github.com/user-attachments/assets/4d3bd7eb-3a5b-4e6e-869e-5b82205ccc14">

### 10.3.1 Hospitalization leave

#### Configuration
Hospitalization leave falls under event-based leave that may have occurrence in one or multiple times or none in a year for an employee. There are two elements of hospitalization leave i.e. during the event and after the event. Event here starts from event date i.e. the date when the employee was hospitalized and ended when released from hospital.

<img width="1204" alt="image" src="https://github.com/user-attachments/assets/002d66d8-f0ca-40ef-96d7-b39feaf486d3">

Generally for the hospitalization or similar leave types, documents issued by respective organization (e.g. hospital release certificate, doctors certificate) is required to be submitted to HR through the leave applicaition. You may make it mandatory at the time of configuration of respective leave profile lines as follows:

<img width="882" alt="image" src="https://github.com/user-attachments/assets/a8151db1-03b8-4528-b7c6-60a36acbb564">



#### Hospitalization leave application

<img width="1600" alt="image" src="https://github.com/user-attachments/assets/fdfbdc29-d305-4b15-bb1d-3c0b5f9c7dd0">

Hospitalization period: Starts from "Event date" and ends on "Event end date"
Post hospitalization period: Start next day of "Event end date" to "End date"

 

# 10.4 Seniority loss due to taking leave without pay
The number of days leave without pay is taken into consideration to reduce the length of service of the employee.

## 10.4.1 Configuration
This rule is setup at [employee category-group rule](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#1071-employee-group-rules) level within the master data.

## 10.4.2 Rule master data

<img width="1124" alt="image" src="https://github.com/user-attachments/assets/a47c921d-c00f-45e1-92f3-cbd10a116656">

Example list of seniority loss:
<img width="1762" alt="image" src="https://github.com/user-attachments/assets/a43a76a1-818a-48ec-8bec-f8c5f7d76c9c">


## 10.4.3 Calculation job
The calculation is based on the above rule which is executed through background job or it can be manually trigger the calculation.

<img width="2036" alt="image" src="https://github.com/user-attachments/assets/f53872e9-9eb2-47d3-8945-6868064018f1">


## 10.4.4 Schedule Quartz job
Schedule job to execute the job:

<img width="1423" alt="image" src="https://github.com/user-attachments/assets/e6c9e291-b828-4287-b2dd-ef72bb83eaeb">

## 10.4.5 The calculation can also be done from Leave balance screen when needed.

<img width="1734" alt="image" src="https://github.com/user-attachments/assets/75372c0d-cac9-4d4d-bc7f-c5ebb15b1538">
