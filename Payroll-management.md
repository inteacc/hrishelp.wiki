# 1.0 PAYROLL PROCESSING

# 1.1 OVERVIEW of Inteacc payroll systems

## 1.1.1 Salary Process Stages

<img width="1116" alt="image" src="https://github.com/user-attachments/assets/c66e3078-bac3-4bcf-bb62-265e62af4ae4" />


## 1.1.2 Salary process

<img width="931" alt="image" src="https://github.com/user-attachments/assets/6320e856-f2a1-47e9-a036-2246fe688ec7" />


## 1.2 Payroll Configuration

The payroll is based on the following key processes:
| Sl | Key steps/processes |
|----|------------------------------------------------------------------------|
| 1. | Salary is defined for individual employees (e.g. [payscale structure,](https://github.com/inteacc/hrishelp/wiki/Payroll-management/_edit#payscale-structure) salary pay scale). |
| 2. | Additional allowances and deductions rules configuration and entitlements are defined ([Allowance rates](https://github.com/inteacc/hrishelp/wiki/Payroll-management/_edit#allowance-rates)). |
| 3. | Employee-specific allowances are maintained through "AllowanceEmpl" |
| 4. | Bonus entitlements and "[Bonus order](https://github.com/inteacc/hrishelp/wiki/Payroll-management#12-bonus-order)" |
| 5. | Manual entry "Salary manual entries" |
| 6. | Attendance policy is configured in the system and attendance logs are interfaced from the attendance machine database. |
| 7. | Leave and work schedule is planned, where applicable. Run Daily attendance summary for the payroll period. |

After the payroll system configuration is complete, it is then [processed for payment ](https://github.com/inteacc/hrishelp/wiki/Payroll-management#salary-payment) by the accounting department.

## 1.3 PAYROLL CHECK-LIST

### 1.3.1 New Company
* Create Payroll rules and update configurations
* Update Pr Payment method Account for the company, operating location, Payment method etc.

### 1.3.2 New Operating Location
* Add First Payroll month for the Operating location in Payroll Rule
* Update Pr Payment method Account for the company, operating location, Payment method etc.

### 1.3.3 New Employee
* Update Salary in Employee profile and make it ready for approval
* Update Attendance Tracking Type in Employee profile
* Update Work-shift / Roster in Employee Profile
* Approve Salary
* Update Employee's Payroll Bank account

### 1.3.4 New Allowance
* Depending on the Mgt Strategy, update the salary in payscale, ALlowance Rate, ALlowance Rate table or employee specific amount
* Maintain the default payment method for each of the allowances

## 1.4 PROCESS SALARY - PAYSCALE employees
Through this process, the salary is generated for the employees with the payscale defined. 

Selection screen

<img width="1794" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/efec82ad-0270-48ca-b61a-f13f7661f483">

### 1.4.1 Create Salary payscale
As a prerequisite for the first time, complete the configuration including the [Allowance rates](https://github.com/inteacc/erphelp/wiki/Payroll-management#allowance-rates). Once the allowance rates are defined, you don't need to define it every month as it is a common configuration, reused perpetually. 

When you create a salary, the initial screen above will appear unfiled except it will be filled in by the default company of the user. In order to proceed, select the company code and operating location. The system will automatically populate the start and end date of the payroll. This is possible since the Inteacc payroll system knows as the last date the salary was paid. Therefore, you will find the "Date from" and "Date to" fields are read-only.

### 1.4.2 Pay period type
Salary can be processed for the full month or fractions of it.

<img width="366" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/8349b0dd-2374-4d54-8919-76eb03aba6fb">

Based on what you select, the "Date to" is automatically updated.

In case you process a fraction of a month's salary, the next salary will take the "Date to"  plus 1 as "Date from" automatically, you don't have to worry about when the last salary is processed.

### Bonus only
This indicates the processed salary includes only bonuses, not any salary of the employees. When this option is selected, selection of bonus order will be mandatory.

### 1.4.3 Bonus order: Company
A salary can be only for a bonus or it can also be a salary + bonus. Before a bonus is processed, a bonus order needs to be created.

### 1.4.4 Other info:
<img width="1418" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/e7a90eaf-2974-4ccf-a91f-f9e3a5bea152">

Some info is automatically populated based on the salary period e.g. calendar year, financial period, financial year, income year, leave year etc.

## 1.5 Bonus order
In order to process any bonus, a Bonus Order has to be created and approved. The bonus order defines the criteria by which employees will be entitled to a full or partial bonus as well and parameters are used to calculate the amount of bonus. The bonus rule included in the bonus order applies to all employees by default. However, in some exceptional cases, this rule may differ from one group of employees to another as well and even it can be exceptional at any individual employee level. Considering these exceptional needs, there is an option where you can define the bonus order rule exception for any payroll group of employees or any employees in the same bonus order. 

A bonus order can be created for one or multiple companies and the "Selected" column of the table should be checked to indicate the bonus applies to the company.

<img width="1572" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/0f113d08-a42a-436d-a27f-37e82be21a4c">

If the "Selected" column is not checked (as above), no bonus for the company employees will be calculated.

## 1.6 Include arrears salary
This option will appear active or inactive automatically depending on how you have configured your respective company's [payroll rule](https://github.com/inteacc/hrishelp/wiki/Payroll-management#payroll-rules). If it is configured to be automatic, this option will always be "checked". Otherwise, the field will remain active to let you choose. Based on the selection the system will include or not include any arrears salary.

### 1.6.1 Salary Increment arrears
When any salary increment is posted to employee, the system checks automatically the effective date and last date when the salary payment has been created for. In such case when the effective date is in the past, the system will create arrears document for each employee as a placeholder to calculate the salary arrears later when the subsequent period's salary is processed.

Example:
<img width="1235" alt="image" src="https://github.com/user-attachments/assets/e17933e7-26a6-4920-98e9-4b580bba5ab1" />


### 1.6.2 Arrears salary calculation
The arrears salary will be calculated automatically by your Inteacc payroll system. 
| When             | The arrears salary is calculated when the salary increment/promotion is posted to an employee's profile. |
|------------------|-------------------------------------------------------------------------------------------------------------|
| What and How     | 1) Arrears salary monthly salary / 30 x days between the effective date and the start date of last salary set ready for payment |
|                  | 2) Fund contribution: The contribution to all fund membership of the employee is also calculated and included in the arrears calculation |

When there is any arrears included in payroll, it will look something like below where you see some allowances are repeated with the indication that it is arrears.

<img width="1245" alt="image" src="https://github.com/user-attachments/assets/243a1348-0d81-4a78-a8d8-f697774db8fa" />


### 1.6.3 Bonus arrears
If there is any bonus paid during the arrears effective period (effective from to effective to), the system calculates the Bonus arrears as follows:
1 Calculate bonus based on the current salary (salary after increment). The same rule is applied when the bonus was calculated during the previous payroll process.
2 Calculate arrears which is difference between the newly calculated bonus (step 1) and the amount of bonus paid based on previous salary

e.g. Previous Basic salary 1000, new basic salary 1200. The arrear period 1 Jan to 31 Mar 2025. The Bonus rule is 100% if basic salary. The arrears amount would be () BTD 200 x 3 = BDT 600


The arrears salary can be paid in any month's salary as per the arrears salary payment decision/rule of the company.


# 2.0 ALLOWANCES
In Inteacc HCM payroll, allowances are completely configurable and entitlements can be defined as per company compensation structure and rules.

Allowances can be managed in few different ways depending on the needs based on the company's compensation policy. The allowance management strategies are as follows:

<img width="591" alt="image" src="https://github.com/user-attachments/assets/0a577d4f-b391-496f-bc59-7d8d7c16a9d6" />

This has been explained in the configuration section of this document.

# 3.0 DEDUCTIONS
Like allowance, deductions are also driven fully automatic that follows the company rules as configured.

### 3.1 PF Deduction
Deduction of provident fund contribution is done automatically based on the membership status, effective date of the employee and fund rules. The system supports membership effective from any date of the month, even fraction of months and the PF contribution is calculated on that basis.

<img width="1734" alt="image" src="https://github.com/user-attachments/assets/02bd5871-b1b4-45b3-9c87-d2122c4b78de" />

### 3.2 Loan instalment deduction
Loan instalment deduction is also done automatically based on the status of loan account of the employee e.g. loan instalment schedule.

### 3.3 Late deduction
Late deduction is processed automatically as per the company policy configured in the system. It can be combination or alone leave deduction and/or salary deduction following the "late deduction rule".

### 3.4 Absent deduction
Absent deduction is processed automatically as per the company policy configured in the system. It can be combination or alone leave deduction and/or salary deduction following the "late deduction rule".

# 4.0 SALARY ON-HOLD AND RELEASE

## 4.1 Salary on-hold
The salary of an employee can be on hold in the event of the following:
* When the [employee separation](https://github.com/inteacc/erphelp/wiki/Organization-and-compensation#05-employee-separation) is initiated
* Manually putting the salary of any employee on hold

### Employee separation process automatically put on hold the salary
<img width="1575" alt="image" src="https://github.com/user-attachments/assets/3e4871d2-0a6b-4a29-b481-6bdc86d22ef3" />


Salary on-hold:

<img width="1586" alt="image" src="https://github.com/user-attachments/assets/a1d178b1-2b17-4f43-a317-8401803184c8" />


When any employee's salary is on-hold, actually the salary is still calculated in "Salary payscale". The salary is only processed up to the effective date if the effective date is falling within the month's salary processed. However, when creating the [Salary Payment](https://github.com/inteacc/erphelp/wiki/Payroll-management#salary-payment), the respective employee's salary is not included in the payment being on hold.

<img width="1765" alt="image" src="https://github.com/user-attachments/assets/7fe72be2-8166-4409-bdfc-3e72ef7f2d0b" />

Salary salary on-hold is created for all the month's between the separation date to separation effective date. You may un-hold the month's as needed.

The on-hold salary can be released anytime before the salary payment is created and if you reprocess salary payscale, the on-hold status of the salary will be removed automatically accordingly.

If the payment has been created from the salary payscale, you can not release the on-hold salary to include it in the salary and payment anymore to keep consistency and control. In such cases, you will always have the option to create a Salary payment from salary on hold. 

<img width="1579" alt="image" src="https://github.com/user-attachments/assets/f5a23049-0ddf-4ed5-88bc-f9979f6664d5" />

When the salary of any employees put on hold, if the payroll for the month is processed but the payment is not created, then the payroll is automatically turned out to be "Calc pending" in order to ensure that the payroll is recalculated before the payment is created. This no employees' salary will pass-through while it is actually on-hold status.


## 4.2 Salary on hold for final settlement
In case of final settlement, the process will automatically include the unpaid salary (on-hold) in the final settlement calculation.


# 5.0 PROCESS SALARY

## 5.1 Salary process stages and tracker

Track and follow up salary processing stages and progress.

<img width="1248" alt="image" src="https://github.com/user-attachments/assets/7c04fe0b-e47d-4893-8947-a3deda6f3188" />


## 5.2 Payroll
Create Payroll to manage the payroll order centrally. This is more useful generally for large organizations. The payroll is the starting point of salary processing. All Salary is processed with reference to the Payroll.

<img width="1260" alt="image" src="https://github.com/user-attachments/assets/0da9c2e4-8127-4aa8-8a2c-0634fbc7ad12" />

Define core attributes of the payroll being processed.

<img width="1263" alt="image" src="https://github.com/user-attachments/assets/7248fc45-ba9d-4e82-9d3d-7d22416041d8" />


## 5.3 Salary Pay scale

After the initial info e.g. Company, Operating location (and Bonus order, if applicable) is selected, save it. You will the go back to the salary payscale list screen below:

<img width="1795" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/3516da39-8ced-448f-8fbc-80faee0cbef8">

Select the "Salary payscale" by clicking on the checkbox on the left column, you will find all available option buttons are activated.
 
<img width="170" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/befdb8d8-9fe4-4c53-a58c-ce0940c68a29">

Click on the "Calc payroll" button to process the salary. The system will calculate the salary of all the employees within the scope included.

## 5.4 VIEW SALARY
Once the salary is processed (calc payroll as above), you can select the salary payscale and click on "Edit" button to open the "salary payscale" where you will find a 2nd tab on top named "Salary details" and one table in the bottom of the screen showing the Journal.

When you go to the "Salary detail" tab, initially you will find the screen contains no data. Click on the "Refresh" button, then the left pane of the split will load the list of employees with payroll-related data.
<img width="1360" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/0f22dda7-65f7-4ebc-81a2-07c5d70c9099">

The salary detail on your right-hand side panes will still no nothing. Select the employee on the left pane by placing the cursor by clicking, then the salary breakdown of the selected employee will be displayed on the top right-hand side pane followed by the amounts by payment method in the bottom right side.

## 5.5 Filtering
In general, you may have hundreds or thousands of employees in one company + operating location, therefore, you will often need to filter employees. In this screen you will find filter options as follows:

<img width="521" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/290f8b8b-b485-487b-9199-04c99ca001ff">

Subject to user authorization, you can create, edit and maintain different filtering options and use when you/any user needs. This is fully user-definable and flexible.




# 6.0 SALARY PAYMENT

## 6.1 Ready for payment
After the salary is processed, the next step is Salary payment. Before you can create a "salary payment" entry, the salary payscale has to be ready for payment by clicking the button "".


<img width="1006" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/a97b0204-f0c6-46f9-bc10-6248a19279f7">

<br/>
<br/>


## 6.2 Salary payment creation

<img width="2044" alt="image" src="https://github.com/user-attachments/assets/794f5bae-c5a6-499e-8f60-dcc6c03006f7" />


### A Salary payment can be consisting of one or more Salary pay scales.

Once you have selected the above info, you can select the Salary payscale to be paid. You can select one or more salary payscale. When Salary payment is processed, the salary on-hold employees are excluded from payment. In such cases, when you want to make payment to the employees on hold, you can include one or multiple on-hold salaries in one payment.

<img width="1551" alt="image" src="https://github.com/user-attachments/assets/741a4fd9-65fb-49b4-8b69-e2e595aea7c1" />

When the selection screen is popped-up after clicking the "Select payscale payroll" button, you will see only those salary payscale that is ready for payment and payment is not created yet. Select the relevant Salary payscale item from the list that will populate the following:

* Show the selected salary payscale
* Load the payment methods and respective total amount per method

<img width="1543" alt="image" src="https://github.com/user-attachments/assets/8b53cadc-3bd8-457f-a04a-b87a94fb892b" />

As you see there are two fields in the above screen empty, the "Bank cash account" and "Payment posting date" will be populated only when you go to the next step and select the respective account for payment execution as below.

## 6.3 Payment method and account

### 6.3.1 Payment method

When a salary payment is created the system automatically summarizes the payment amount by payment method applicable automatically according to the configuration.

This step will be unnecessary if the manual selection of account option is not selected as [configured for the payment method and account setup.](https://github.com/inteacc/hrishelp/wiki/Payroll-management#203-payment-account-configuration).

### 6.3.2 Salary payment account
The salary payment account selection has many different options to select one from. Most of them are automatic and one is manual i.e. selection of Payment Account e.g. Bank account, Bikash account etc. process is managed as per the configuration you may have explained [in Configuration section](https://github.com/inteacc/hrishelp/wiki/Payroll-management#203-payment-account-configuration) of this user guide.


Selection of Account manually after creation of payment.
In this step, select the payment account which will be filtered automatically based on the respective payment method, e.g. Bank, Cash, Mobile banking, Bikash etc. Select the respective account for disbursement of salary.

<img width="1769" alt="image" src="https://github.com/user-attachments/assets/cd34a202-79c2-40ab-9a51-9621c3bc5dc8" />

Select the edit screen as indicated above to update the payment accounts.

## 6.4 Payment done
After the payment of one or all payment methods are processed e.g. payment advice sent to the Bank, update this status to keep the salary advice and status exact same. After you update the payment as done, the Salary payment will be locked to revert.

<img width="1757" alt="image" src="https://github.com/user-attachments/assets/73209e2c-25dd-4674-9790-51c51799b55f" />

If the "payment done" is updated, the Salary payment is ready for posting.

## 6.5 Post payment

Process this to post the payment. Once this process is executed, the payment by the method of the related salary payment is locked and no further changes can be done.

Menu: Payroll > Salary payment by method

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/2497190f-d5a6-4dd3-81d7-c3f4c6e65cde" />

Once this process is done, the respective payroll payment is ready for processing the accounting journals.




# 7.0 PAYROLL COST ALLOCATION
The payroll cost can be allocated to different cost centers/projects based on the associated section/project of the individual employees.

The steps are:
1. Assign cost center to Section / project which is associated with employee profiles
1. Assign reallocation of employee cost to one or more sections/projects
1. Calculate and display employee-wise cost allocation

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/1db90088-c602-4c5a-9770-a7cf6169c850">

## 7.1 Assign cost centre to section

<img width="1268" alt="image" src="https://github.com/user-attachments/assets/5898eeab-58b8-406d-8bd5-663d38302880">


## 7.2 Reallocation of employee cost to other cost centres

Since every employee profile has section / project assigned, the system automatically assigned the respective employee's payroll cost 100% to the default cost centre.

However, in some cases, one employee's payroll cost requires to be allocated to one or more cost centres / projects. In those cases, use the following screen to define the allocation %. 

<img width="1791" alt="image" src="https://github.com/user-attachments/assets/c44d4470-db38-4258-9ed0-9cf2280a5c70">

After you set the reallocation %, the system will automatically update the remaining % to the default cost centre. Thus the payroll cost is directly allocated to different cost centres for each and every employees.

## 7.3 Allocation of payroll cost

This process will allocate employment cost (CTC - Cost to company) into different sections/projects. The process will also generate journals for posting to the general ledger.

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/1a277dd0-2bfb-4ee9-8e5f-f4f01d3ced0e" />

# 8.0 PAYROLL RECONCILIATION

## 8.1 Create reconciliation

Create Payroll reconciliation by selecting the base and the salary payscale to be reconciled.

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/9010e01a-2fa7-485e-ad47-4d20bae9c8a9" />

## 8.2 Calculate the reconciliation

Click the refresh button to calculate/recalculate the reconcialiation - 

<img width="1767" alt="image" src="https://github.com/user-attachments/assets/f9f23591-bf8f-4e96-b0c9-7fbdf15dc8ae" />

## 8.3 Display reconciliation

<img width="1764" alt="image" src="https://github.com/user-attachments/assets/ecf8f518-ca75-4dbe-ba38-b318975eedbf" />


Display changes by employees and change type - 

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/06ee853d-8a88-4ef6-8647-98a6e8be3584" />

## 8.4 Confirm Reconciled
### 8.4.1 Define the allowance /deductions mandatory for reconciliation
You can define different allowances/deductions mandatory to be checked in payroll reconciliation without wich the Payroll Salary can not be released. This is maintained in [Payroll Rule ](https://github.com/inteacc/hrishelp/wiki/Payroll-management#228-payroll-reconciliation---allowance-checklist).

<img width="1262" alt="image" src="https://github.com/user-attachments/assets/7c99f00d-bf73-4657-9849-9b53e133dde2" />

Select the reconciliation item you want to review and confirm and Edit -

<img width="1262" alt="image" src="https://github.com/user-attachments/assets/fac5ccbc-803a-4653-8859-8b9d6c3d5e37" />

Check confirmation and add notes to explain the validation.

## 9.0 Leave encashment

<img width="252" alt="image" src="https://github.com/user-attachments/assets/10ddc18a-b9b0-4292-9e42-a8f4c4933e02" />

### 9.1 Leave encashment rule

<img width="1480" alt="image" src="https://github.com/user-attachments/assets/5d826d75-006a-4d55-a9f4-ce723d1734a5" />

Create the rule for each employee category as it may vary even further e.g. Employee group as below.

<img width="1479" alt="image" src="https://github.com/user-attachments/assets/04cfe56e-e532-44c6-84b7-114b28edbf02" />


### 9.2 Allowance Rate
Create/Maintain Allowance Rate for Leave Encashment.

<img width="1258" alt="image" src="https://github.com/user-attachments/assets/b22317b1-6185-4180-b2ae-5b5851d9ee97" />


### 9.3 Leave encashment order

Create encashment order to process the payment.

<img width="1484" alt="image" src="https://github.com/user-attachments/assets/d73a4126-829e-46a4-ad30-4dbae394c00e" />

### 9.4 Leave encashment calc

<img width="1480" alt="image" src="https://github.com/user-attachments/assets/d442f42d-99b5-4e09-b447-c112a8acc157" />


### 9.5 Leave encashment payment
After the leave encashment calculation is done and approved, it is ready for creation of payment by the authorized user(s).

<img width="1494" alt="image" src="https://github.com/user-attachments/assets/78c917d0-20eb-45bc-ba08-fbc3687c88f4" />


### 9.6 Configuration of Leave encash rule

Maintain the rules in "Payroll rule" of the company.

<img width="1483" alt="image" src="https://github.com/user-attachments/assets/6b4557cf-cad1-451d-b24a-b831bf13e3c6" />

The payment can be integrated with the regular payroll process that automatically includes the approved leave encashment order during salary calculation.

If the separate payment option is selected in the payroll rule, it will not be included in the payroll calculation, will be ready for payment outside the payroll.

### 9.7 Leave encashment - Allowance Rate
If you want to process leave encashment with salary, you have to maintain specific Allowance Rate for leave Encashment.

### 9.8 Calc Method
The calculation method of leave encashment is driven through the following sequence.
1) If Allowance Rate for Leave Encashment is maintained (with AllowanceCalcOn.LeaveEncasDays), the system automatically picks the calc method defined there for the respective employee category and employee group. 

Note that, you have to create an Allowance for the leave encashment which will be configured to calc on the leave encash days.

2) If the above is not available, then the system picks "Notice Pay Calc Method" from the Payroll rule of the company.


# 20.0 CONFIGURATION AND MASTER DATA

## 20.1 Payroll is calculated through four different routes:
- Salary pay scale/pay structure
- Allowance rates
- Allowance Empl
- Manual entry

### 20.1.1 Salary pay scale/payscale structure
Salary structure is defined to have a standard breakdown of total salary into components. 

The salary payscale or payscale structure is selected in the employee profile to have the breakdown of gross salary into allowances -
<img width="1493" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/8cd857dd-b2a0-4ba9-b6b5-d583b41a7852">

Depending on the configuration of the payscale the total salary amount may be broken down into allowances automatically-
<img width="1493" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/8c4fa901-1f26-4555-9b6f-f99c143e773f">


## 20.2 Payment method

Select salary Payment method and payment account mapping rules.

<img width="1272" alt="image" src="https://github.com/user-attachments/assets/b34f8949-3380-4559-86bc-ea73ef2d20cb" />

When you select the payment account mapping option as to select during payment, you will have option to select only one account per payment method per Salary payscale but this gives you freedom of choice from any account (Bank, Cash, ...) you want to select by payment method. For other options, selection is done automatically when you may map with multiple payment accounts within the same payment method that will come through the mapping option you select.


### 20.2.1 Payment method rule
You select primarily in the Payroll rule to define whether the payment is made based on the default payment set by allowance or by employee.


### 20.2.2 Payroll Payment method
From Master data > Payroll 
<img width="1713" alt="image" src="https://github.com/user-attachments/assets/4b23b0cd-64d5-4e8a-94ba-5848cb8d40c8">

### 20.2.3 Allowance payment method map
From Payroll >
When the default payment method is selected at the Allowance level, maintain this table to assign the payment method per Allowance.
<img width="1721" alt="image" src="https://github.com/user-attachments/assets/6b43cfd8-61a2-40f8-9f42-35fa404824f0">


### 20.2.4 Employee - allowance - payment method map

From payroll menu 
This option is used only for exceptions to the Allowance-Payment method map.

<img width="1161" alt="image" src="https://github.com/user-attachments/assets/92c24f70-75af-4288-a997-f3250e59a7d6" />

In case you need to make exception in full for all allowances, you may select the checkbox to apply this exception to all allowances/deduction. This check selection will enable you to create the exception for all allowances/deductions automatically in one-time entry.

In future, if you want the employee back to company default setting i.e. payment method by Allowances, then delete all rows of that employee by filtering the employee and select all > delete


## 20.3 Payment account configuration
Payment account selection can have one of many available options. You first set the rule in Payroll rules as follows:

### 20.3.1 Payment account selection Rule
 
<img width="1070" alt="image" src="https://github.com/user-attachments/assets/d7e71a3a-e3fd-4b28-b468-235fc9c66100" />

Options:

| **Pr Pmt Acct Selection**           | **Description**                                                       | **Usage**                                                                                                                                                     |
|-------------------------------------|-------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Select in salary payment            | No additional mapping is required for payment accounts.                | Use when accounts are determined directly during salary payments without employee, department, or company-specific mappings.                                   |
| Map with employee                   | Payment accounts are mapped for individual employees.                  | Use when you need to configure specific payment accounts for each employee based on their profile or specific requirements.                                    |
| Map with department                 | Payment accounts are mapped to departments.                            | Use when the mapping is based on the department level, such as when all employees in a department share the same payment account configuration.               |
| Map with company                    | Payment accounts are mapped to the entire company.                     | Use when there is a single payment account mapping that applies across the entire company, without variations by employee or department.                      |
| Map with department and operating location | Payment accounts are mapped to both departments and operating locations. | Use when payment account mapping depends on a combination of department and the operating location, providing a more granular level of control and flexibility. |



### 20.3.1 Mapping Payment accounts

Menu path: Payroll > Pr Pmt Method Account map

This screen will load the required fields automatically based on the Option configured in Payroll rule.

Select the Company followed, it will automatically load all existing mapping of the company. If you want to refresh, click on the refresh button to load the mapping not done yet e.g. New employees joined, new department created, as the case may be.

<img width="1546" alt="image" src="https://github.com/user-attachments/assets/876dae55-89a1-4ffc-ae24-9a4ad89f7011" />

If you want to update account of multiple rows, just (1) Select company (2) select the rows and (3) Click update account button (4) Select the account to be mapped with. 

### 20.3.2 Payment selection automatic

When you select mapping of Payment account (Bank, Cash..) through either of company, department, operating location, employee etc.) in this configuration process explained, the selection of the payment account will be fully automatic when you select process the salary and create the Salary payment. 

<img width="1999" alt="image" src="https://github.com/user-attachments/assets/6907644d-4bbe-43ff-ab55-ac7fbe57abd4" />

You just need to select the Salary payment by method and generate payment advice.


## 20.4 Payment selection in Payment

When you select the following payment account mapping option (selection in salary payment, manually) - 

<img width="714" alt="image" src="https://github.com/user-attachments/assets/d6ef5bed-2f86-4113-89b6-4853b95d7be8" />

At the time of Salary payment creation the payment method and amount is summarized automatically but you will have to select the Payment account (Bank account, Cash account, Mobile pay...) manually for the Salary payscale. 

<img width="1199" alt="image" src="https://github.com/user-attachments/assets/ef864b58-2c49-42da-9df8-2b9367e6ab15" />



# 21.0 ALLOWANCE CONFIGURATION
Allowances may have one of the following strategies:
1. Managed in payscale
1. Calculated on dynamic attributes
1. Calc with allowance rates
1. Manual entry
1. Employee specific special
1. Arrears sub-total

## 21.1 Managed in payscale
Define this when the allowance is managed in payscale.

<img width="1738" alt="image" src="https://github.com/user-attachments/assets/8bea67a1-ec70-4adc-9af5-f0bba0950d4d" />

Example of such allowances are: Basic salary, house rent, conveyance, medical etc.
When you create payscal structure, allowances with this strategy will be available for selection.

<img width="1738" alt="image" src="https://github.com/user-attachments/assets/7301dd72-c178-47fd-9af2-686385c43ce7" />


## 21.2 Calculated on dynamic attributes

The allowances or deductions which are not part of the salary structure but calculated on specific attributes are configured as follows:

<img width="1740" alt="image" src="https://github.com/user-attachments/assets/47e53f98-547b-40a3-b523-03a086a56981" />

Examples: PF contribution, DPS Contribution, Payroll tax deduction, Festival bonus etc.


## 21.3 Calculated with allowance rate

Generally, the main salary is defined in the pay scale of the employees or a lump-sum amount in a smaller number of cases while the pay scale can be fixed or dynamic. Apart from such payscale-defined salary, if your organization has some other allowances or deductions which is calculated on specific variables then you can use the process defined in this section.

<img width="1639" alt="image" src="https://github.com/user-attachments/assets/bfbda4b5-a6d6-42ad-9772-05bcb927580a" />

For example, overtime pay is dependent on number of hours the employee worked over the standard working hours. This type of salary component can be defined by you as a user with appropriate access rights. Some examples are:

* Overtime
* Night allowance
* Attendance bonus
* Food allowance
* Absent deduction
* [Late penalty](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#employee-category)

<img width="1292" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/c5f93082-1829-43b3-92e0-9b7bef2d9e91">

### Allowance calc on:
By design, it is a configurable system that you can define any type of allowances or deductions based on the following information where applicable to employees:

<img width="1273" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/36019f1e-8225-48f2-84a6-4081b7d11069">

- Overtime hours: Hours of overtime worked, from leave and attendance module
- Leave without pay days: Number of days leave without pay
- Late attendance days: Number of days late
- Absent days: Number of days absent
- Present days: number of days present
- Present nights: number of days worked at night
- Punctual attendance etc.: If the employees had punctual attendance during the month i.e. no absent, no late. etc. to be defined.
- Rate table: Table of rates maintained by grade and other attributes
- Special allowance rate table: Rate table that is used to define rates per level e.g. Motorcycle allowance

The above parameters are again definable through configuration by any advanced user.

#### How it works - attendance data into salary computation
Employees attendance log interfaced data from the machine database, leave data, etc. is used in line with the rule settings of the company to calculate the above parameter values e.g. overtime hours, leave without pay days, etc. The calculation of allowances is based on such parameter values which are derived automatically followed by the calculation rules defined e.g. how the overtime allowance is calculated. Thus, most of the calculations from primary data collection to bank advice to pay salary in the Inteacc payroll system is fully automatic.



### Rate table
<img width="1262" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/3be6c6bb-6d52-4050-8b92-e7b2c327e7f7">

### Header entry
Allowance: The selected allowance is used by the payroll system reflecting the salary component in the salary sheet. 

Calc on: Select the pre-defined [calculation methods](https://github.com/inteacc/hrishelp/wiki/Payroll-management#calc-method) of the allowance. For example, overtime is calculated on "Hours of overtime work", night allowance is calculated on the number of nights the employee worked, etc.

### 21.3.2 Special allowance

#### 21.3.2.1 Allowance
Special allowance based on loan or specific approval e.g. Motorcycle allowance where the rate per month is dependent on the levels or some other criteria as definable.

<img width="1482" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/c3ba5885-524a-4af8-9207-1fcd0cad0817">

#### 21.3.2.2 Levels
Levels, which are user definable can be used to set different rates per level. e.g. Usage level of motorcycles for official purposes may give the option to set different amounts of allowance.

<img width="779" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/d233b3e6-7a7c-43aa-9251-9dda0cef4d59">

#### 21.3.2.3 Special allowance rule

Define allowance amount based on the levels
<img width="1359" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/c8c98f7d-e729-439b-9b55-5a8d13b0c4c5">


#### 21.3.2.4 Loan type and special allowance
If there is any special loan type that lets employees claim specific allowance then the loan type to be defined will indicate this.

<img width="1553" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/081494e6-5412-462c-97f2-bca64e9753d7">

#### 21.3.2.5 Loan and related special allowance
When any specific loan has a direct link to a specific allowance, the application for that particular loan type will require the level of usage to assign appropriate allowance for the respective employee e.g. Motorcycle loan by which an employee may be entitled to an allowance and the amount may vary based on usage level. This level is selected at the time of application for the loan type.

<img width="1205" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/a0c782ca-ea9b-4acc-addb-38cf337a1c13">

#### 21.3.2.6 Application for Special Allowance Entitlement
If the employee doesn't have any loan associated with the special allowance, the applicant may qualify for a special allowance with a different rate, for which the employee may apply using this option. 
 
<img width="1468" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/fc0b06b9-6a31-442b-a1f1-59ea3184379a">

If there is any loan active related to this special allowance (e.g. Motorcycle loan) this application process will automatically check and prevent from applying.

#### 21.3.2.7 Special allowance and loan with subsidy defined by rule
When the Allowance is not related to usage level but directly linked to the amount defined e.g. per Employee grade or employee group etc. then the configuration will be very similar to the above except the "Spl Allowance Cat" in "Spl Allow rule". e.g. mobile device loan, car loan etc. where loan installment subsidy is paid by the company at the rate defined by employee grade or so.

Please see below how is it configured in a few simple steps:

### Configuration
#### Step 1: Create allowance rate table
<img width="942" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/39d4da65-285e-489f-bcdb-8906eedc6823">

<img width="609" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/d7e5c7ac-100c-41df-bde9-bbcbc967d088">

Select the Device loan category

### Step 2: 
Create the corresponding loan type in the Loan module. Notice that the Special Allowance rule is selected. 

<img width="1745" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/21918e8d-579b-4049-8536-df797e934460">

### Step 3:
Create the corresponding "Allowance" in the Payroll master data module. Select the options as indicated below.

<img width="1617" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/c9443d43-4708-4a03-8b02-6e752cf85c12">

### Step 4:
Create the corresponding "Allowance rate" in the Payroll module.

<img width="1629" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/70298dee-74a8-49ba-9019-cecb781d15c6">

Now you are all set. The system will start adding the device subsidy according to the employee's respective grade or group as defined automatically. If the employee's grade is changed, the system will automatically start calculating the allowance as per the new grade of the employee, no manual action is needed.

### 21.3.3 Application for level change
There is an option in self-service, the employees can use to apply change of special allowance, allowance level etc.



## 21.4 Manual entry
In your Inteacc payroll system, most of the allowances are configured to work dynamically without any manual steps. However, as exceptional cases, you may need to use manual way of managing some allowance for which you can use this option.

When the allowance is calculated with this Manual entry strategy, the allowance will be available to use in manual entry.

<img width="1522" alt="image" src="https://github.com/user-attachments/assets/38778383-401c-4f1c-80c1-f84c87d02885" />

For example: Donation, Distance allowance, Transportation deduction, Day care charge, performance bonus etc.

## 21.5 Employee specific special (AllowanceEmpl)

<img width="1282" alt="image" src="https://github.com/user-attachments/assets/f7de3ca5-1dee-4715-a78a-696c86ff2a45" />

The employee-specific allowances and deductions are processed in this option. Enter info per employee. 
<img width="1505" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/14838d09-3461-4130-af66-27ad90081f94">

#### 21.5.1 AllowanceRate - special

<img width="1356" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/4df069d9-e62c-4364-b060-0fb02148de4c">

### Detail definition of the rules
Payroll group: Select the respective payroll group of the employees. The payroll group a master data and is linked to the employee profile. The structure of payroll groups is based on your need to classify employees into different groups defining such allowance entitlements.

A company/organization may have one or many different calculation methods depending on the size and complexities of the organization.

Calc method: Select the calculation method to be used in calculating the allowance for the employees under the payroll group. The calc method is also user-defined.

### Exceptional employees
You can define any exception for any specific employees from the above configuration by payroll group. Go to the employee tab and define accordingly. The exception can be to include or exclude or even for a calculation method.

<img width="1556" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/c5554c77-db5b-4e2c-aa5b-ad9b9f0b1e61">

Use cases: When one or more employees are entitled to get specific allowances/deductions but they do not fall under the employee category entitled to. In such cases, include them. Another example of inclusion could be, that one or more employees are entitled to have the allowance/deductions calculated differently, then include them here with the specific calculation method. On the contrary, you can exclude one or more employees who fall under the employee category/payroll group who are entitled to have an allowance/deductions.

There are different criteria can be used as follows:

<img width="803" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/70963e22-fa2c-4754-b0b0-13dc7fe5e710">

### Rate type
#### Allowance:
When the rate type "Allowance" is selected, you will have the option to select the rate table which is considered to be the allowance amount for the criteria selected. 


#### Ceiling rate:
When the rate type "Ceiling rate" is selected, you will have the option to select the rate table which is considered to be the ceiling amount to be deducted from the actual expense incurred. Thus, if the actual expense is more than the ceiling rate, the additional amount is to be deducted from the salary.  



## 22.0 Payroll rules

Create and maintain one payroll rule for every company. The menu option is located in **Master data > Payroll**.

<img width="1782" alt="image" src="https://github.com/user-attachments/assets/b444f4e3-b578-405b-85c2-012ec0318c94">

### 22.1 Payroll rule summary

A payroll rule configuration is used to steer different calculations and business processes without requiring manual inputs. The Inteacc payroll system provides significant benefits in managing and executing payrolls efficiently.

### Payroll Rule Configuration

| **Attribute**                           | **Description and Usage**                                                                                                                                    |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Rule No. and Name**                   | The code and name by which the rule can be searched or referred.                                                                                             |
| **Company**                             | The company to which this rule applies. Each company may have its own set of rules.                                                                          |
| **Payroll Month Period**                | Defines how the payroll month is defined: <br/> 1 - Calendar month: The system follows the English calendar month for payroll. <br/> 2 - Specific day of the month: The month starts from a specific day of the previous month (e.g., starts from 26 March 2025 to 25 April 2025). |
| **House Rent Allowance**                | The allowance related to house rent, selected from allowance master data.                                                                                     |
| **Salary Round Allowance**              | The allowance used to round off the salary.                                                                                                                  |

### 22.2 Arrear and Bonus Rules

| **Attribute**                           | **Description and Usage**                                                                                                                                    |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Incl Arrear Salary in PR Auto**        | If you select this option, arrear salary will be included in payroll automatically after it is calculated based on the respective Salary increment/promotion entries of the employees. When the user posts salary increment/promotion only after that the arrear will be calculated. If you do not check this option, your Inteacc system will take it as you like the manual option to select in which payroll cycle you want to include the arrear payment. |
| **Pay Arrear in Following Month**        | If you check this option, when you have selected the above option 'Incl arrear salary in PR auto', then the arrear will be included in the payroll of the following month from the effective date of increment/promotion. Otherwise, it will be in the month of the effective date, if the salary is not paid yet. If the salary is already paid for the effective month, of course, the salary will be calculated up to the new period start date as arrear. |
| **Allowance Arrear Salary**             | Select the relevant allowance for arrear salary.                                                                                                              |
| **Allowance Arrear PF Deduction**       | Select the allowance for arrear Provident Fund (PF) deduction.                                                                                                |

### 22.3 Bonus Entitlements

| **Attribute**                           | **Description and Usage**                                                                                                                                    |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Bonus Base Salary Month**             | Defines the base month for calculating bonus (current or previous month).                                                                                     |
| **Use Employee Bonus Entitlement Table**| Select this option if you want to map employees to different optional bonus related to religion and their payment time. If not selected, all the employees will be included under the employee category selected for the bonus. |
| **Allowance Bonus Provision**           | Select the allowance related to bonus provisions.                                                                                                            |
| **Bonus Provision Calculation**         | Checkbox to include bonus provisions in calculations.                                                                                                        |

### 22.4 Bonus rule by Employee Categories

<img width="1785" alt="image" src="https://github.com/user-attachments/assets/b42d5575-bbcf-426a-9639-53f0cebf487f">


| **Attribute**                           | **Description and Usage**                                                                                                                                    |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Min Job Length Bonus**                | Company-wide rule for any employee to be entitled to getting a bonus. This rule is automatically applied in Bonus order creation of the company. However, the parameters can be changed by the authorized user in the Bonus order. This job length is measured by days. |
| **Pro-rata Bonus for New Employees**    | Checkbox to enable pro-rata bonus calculation for new employees.                                                                                              |
| **Pro-rata Bonus Minimum Job Length**   | Defines the minimum job length (in months) for pro-rata bonus eligibility.                                                                                    |
| **Month Round Rule**                    | Defines the rounding rule for bonus calculations (e.g., Round floor).                                                                                         |
| **Bonus Provision Base**                | Defines whether the bonus provision is based on Basic salary or Gross salary.                                                                                 |
| **Bonus Provision Amount**              | Defines the fixed amount or percentage used for bonus provisions.                                                                                             |
| **Bonus Provision Multiplier**          | Defines the multiplier applied to the bonus provision calculation.                                                                                            |

### 22.5 Income Tax and Other Rules

<img width="1783" alt="image" src="https://github.com/user-attachments/assets/a34e5111-2728-4fa3-a9e9-251c00d3e510">


| **Attribute**                           | **Description and Usage**                                                                                                                                    |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Allowance - Tax Deduction**           | Select the allowance master data related to the income tax of employees (TDS) for the company.                                                                |
| **Income Tax Auto Calc.**               | Checked, when the tax module of the country is integrated. In such a case, the income tax is automatically calculated and deducted from the salary.            |
| **Retirement Age**                      | Define the age of the employees in years.                                                                                                                    |
| **One Manual Entry Per Month**          | This rule applies to the manual entry of salary components. When checked, more than one transaction entry for any employee is restricted.                     |
| **Leave Encashment Allowed**            | Checkbox to allow leave encashment.                                                                                                                          |
| **Leave Encashment Payment Method**     | Defines whether leave encashment is processed via payroll or separate payment process.                                                                        |
| **Notice Pay Calc Method**              | Select the calculation method used for notice pay, at the time of separation of the employees.                                                                |
| **Earned Leave Pay Calc Method**        | Select the calculation method used for calculating the notice pay, at the time of separation of the employees or encashed during employment, if the company has such policy. |
| **Control Account**                     | Selected control account (accounting) is used to use the relevant GL Accounts of the company during the processing of various journals for the general ledger. There is another control account (Control account Pr) which is used to map different allowances to different GL Accounts. |

### 22.6 Salary Payment Bank Account

<img width="1788" alt="image" src="https://github.com/user-attachments/assets/0cab28be-5093-45d0-af4c-e441f498e982">

| **Attribute**                           | **Description and Usage**                                                                                                                                    |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Payroll Bank, Cash, and Mobile Bank Account** | Create those master data first and then select from here so that when a salary payment is processed, the system automatically uses the respective bank/cash account. |
| **Payroll Bank Map**                    | Defines the bank mapping level: <br/> - **Company level** <br/> - **Department level**                                                                       |
| **Payment Method Rule**                 | Defines the default payment method: <br/> - **Employee level default** <br/> - **Allowance level default**                                                   |
| **Bank Account**                        | Lists the bank accounts associated with departments for salary payments.                                                                                      |

### 22.7 Operating Location - First Payroll Month

| **Attribute**                           | **Description and Usage**                                                                                                                                    |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Operating Location and First Salary Month** | You can define all relevant operating locations of the company and the month from when the first month's salary will be generated from the Inteacc Payroll system. |
| **First Calendar Year**                 | Defines the first calendar year for the payroll process.                                                                                                     |
| **First Payroll Month**                 | Defines the first payroll month for each operating location.                                                                                                 |
                                                                                               |


### 22.8 Payroll Reconciliation - Allowance checklist
Add the list of allowances / Deductions you want to make mandatory in the Payroll Reconciliation.

<img width="1276" alt="image" src="https://github.com/user-attachments/assets/b1e65686-b761-4378-bcdb-bddeb93dd624" />


### 22.9 Payroll Report map
This helps using different format for different companies within the group for the same report. For example, the salary sheet may contain different allowances or even the layout. This is a mandatory table to be maintained in order to have the report format selected by the system automatically at runtime.

<img width="1315" alt="image" src="https://github.com/user-attachments/assets/ba6f4089-d440-4b59-bb41-341602a71e11" />



## 23.0 Payscale structure

The pay scale structure defines how the total salary of an employee is structured and calculations are made. 
<br/>
<img width="1793" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/910ed8dc-83bc-4036-ac40-0b617dab5c38">

| Attribute          | Description and usage                                                                                                 |
|----------------|----------------------------------------------------------------------------------------------------------------|
| Payscale type          | There are different types of profiles available that you can choose from - <br/> 1 - Percentage of basic and allowance to total salary  <br/>  2 - Percentage of basic and allowance to Gross salary  <br/>  3 - Percentage of allowance to Basic salary  <br/> 4 - Fixed amount   |
| Ps net of secondary pmt  | Defines if the payscale is net of secondary payment amount where the input amount is divided into secondary and primary payment amounts |

After defining the rest of the attributes, click on the "Load allowance" button, allowances will be automatically loaded.

## 23.1 Pay scales and Pay structure

### 23.1.1 Payscale structure
Payscale structure can defined with different options like 
1) Secondary payment i.e. a portion of salary is paid through cash
2) With or without a salary band. Salary bands can be of two different types i.e. min-max or fixed salary per slab.

<img width="1677" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/8a202107-dd22-48b4-8a77-2e7b95e0b769">

The allowances, as components of the salary can be defined to be % of Basic, % of gross salary etc. It can also be defined as fixed. Both allowance and deductions can be defined at the salary structure level.

### 23.1.2 Payscale
Salay payscale can be defined using the payscale structure if needed.

### 

## 24.0 Bonus rules and entitlements

### 24.1 Bonus list

You may create as many bonus events as you may have in the company. 

<img width="471" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/ca95ae9a-37b1-4b17-bcd6-bcd873383c7a">

### 23.2 Pay scale structure map
There are two different options:

* Common
* Pay-Scale Structure Map

When you select Pay Scale Structure map, it is mapping of Pay-scale structure, Employee Category, Grade and Pay-scale structure.

<img width="1279" alt="image" src="https://github.com/user-attachments/assets/8bac1fe8-ce61-4aed-902c-3d6ccdbb85ac" />

When you select those fields, the mapped Pay Scale Structure is selected for the employee in employee profile automatically.


### 24.2 Empl Bonus Entitlement - default rules
When a company disburses bonuses during religious vacation time, it needs to link the bonus pay plan with the respective employees religion. This table is used to map. When an employee has only one religious event or holiday and bonus while the employee is entitled to get more than one bonus, the 1st bonus is paid during the employee's respective religious vacation and the 2nd one is paid in another event.


### 24.3 Bonus entitlements
Like salary, bonus is also defined per employee. In order to make it easy, you can use the refresh button on the list screen of Empl Bonus entitlement of employees as below. This will automatically load active employees who are new and not defined yet. The calculation base is automatically filled in which you can change if needed. The number of bonuses (per year) is set to 0 for newly loaded employees. Based on the terms of employment HR user will update the number of bonuses.

<img width="1756" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/d1dd205d-38c4-4a84-8180-8b88af6de115">

When the bonus order is created to process the bonus, this bonus entitlement file will be used in combination with the Bonus religion map.

### 24.4 Bonus entitlement exception
For any exception to the above rules, the bonus option and list of bonuses have to be selected in the Employee profile

<img width="1972" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/96099a30-fa13-41fd-bd00-0295985b52bc">


# 25.0 PROVISIONS
## 13.1 Insurance Provisions
Monthly calculation of the provision for insurance per employee

### 25.1.1 Provision rate and criteria

Update employee category-wise monthly provision amount
<img width="1069" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/5a1c1bb2-c576-44de-b123-2f5ca9c5210a">


### 25.2 Healthcare insurance provision
In Employee Provision Insurance, click "Refresh", and you will prompted to select the type of provision and date (that indicates the month).

<img width="1677" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/2bf3f292-d025-4430-a968-7dca3419a371">


### 25.3 Life insurance provision

For the life-insurance provision like the Healthcare insurance provision, select the respective EmplProvision from the pop-up after clicking the "Refresh" button, it will automatically calculate the provision per employee @ provision per employee per month.

## 26.0 Master data

### 26.1 Allowance

Allowances are defined as master data with some important attributes that drive how the respective allowances are used and amount is calculated.

<img width="1696" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/9c37e3e4-ab52-4500-a4bc-f77bff3c97fa">

<br/>
<br/>
An allowance may have either of the following attributes:


| Attribute                        | Usage and behavior                                                                                                           |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| 1 - Managed in payscale         | These allowances are simply part of the pay scale or payscale structure. No calculation is necessary.                     |
| 2 - Calc with dynamic attributes | These allowances are calculated automatically based on the selected option (listed below). You do not need to define it in the salary payscale structure or payscale. Inteacc Payroll system will dynamically pick as applicable and process the salary with this allowance automatically. This attribute may have one of the following three options: <br/> - Loan installment <br/> - Fund contribution <br/> - Bonus |
| 3 - Calc with allowance rate     | This type of allowance is calculated only when you have maintained [Allowance rate](https://github.com/inteacc/hrishelp/wiki/Payroll-management/_edit#allowance-rates). The pay amount is calculated automatically. |
| 4 - Manual entry                 | You can manually enter the lumpsum amount as an exception to any entitlements with this manual option which is not generally used extensively, and should be avoided          |

When you create any new Allowance, do not forget to map it with the GL Account in [Control account PR](https://github.com/inteacc/hrishelp/wiki/Payroll-management#601-control-account-pr).



### 26.2 Control account

The control account is used to process journals for Accounting module as well as for fund accounts e.g. Provident fund.

<img width="1485" alt="image" src="https://github.com/user-attachments/assets/72fd88c6-bad8-4bcd-861a-b935252881ae" />

#### 26.2.1 GL Account
Before you can manage the control account, create GL account first, especially those Account heads used in the control account.

Menu: Master data > Accounts > Account
<img width="1478" alt="image" src="https://github.com/user-attachments/assets/66bf7f53-ba9f-4c26-bb08-e0e44a535eb0" />

You will also create the Account group before the Account creation.

<img width="1505" alt="image" src="https://github.com/user-attachments/assets/27f53233-62a5-4ef6-b9c9-64835de4b6dd" />


### 26.3 Control account PR

The "control account pr" is used to map different allowances with the GL Accounts which is used to generate journals from payroll to general ledger. The control account pr is mapped with employee profiles through [Section ](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#section) that the employee works under.


<img width="1734" alt="image" src="https://github.com/user-attachments/assets/9a51be9d-db9f-40cd-845c-c8494240c789" />



### 26.4 OT rounding rules
Defines how the overtime hours are rounded to the nearest decimal places.

### 26.5 Calc method
The calculation method is user-definable and can configure the system. A calculation method can be used in one or multiple calculation process in payroll systems e.g. overtime allowance, earned leave allowances etc.

Here is a snapshot of typical calculation methods.

<img width="1697" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/673adb26-79fc-48f7-a514-cb8701d303fa">
<br/>
<br/>
The below table shows how different value selections in different fields of the calculation method can change the calculation to your desired level.

| Field          | Meaning and usage                                                                                                 |
|----------------|----------------------------------------------------------------------------------------------------------------|
| Name           | Name of the calculation rule that you can select in different calculation configurations                  |
| Days of month  | Select the "Days of month" rule to let the system determine calculations for allowances or entitlements. You have various options to choose from when defining date assumptions, i.e., <br/> - Calendar days <br/> - Working days based on the company's holiday Calendar <br/> - Fixed number of days |
| Calc on        | The calculation base can be one of the following: <br/> - Basic salary <br/> - Gross salary <br/> -Total salary <br/> - Fixed amount |
| Fixed monthly days | This is applicable only when the fixed number of days option is selected in the "days of month" field. Dynamic value is automatically calculated/assigned |
| Working hours per day | Enter the value based on the working hours per day of the company |
| Factor         | This additional parameter can be used to supplement the calculation e.g. in overtime calculation, especially if that is based on the basic salary, factor 2 is used. In all other cases, the default value would be 1 |
| Change base day to gross salary  | This is only applicable to "Basic salary" selected as Calc-on. When selecting this option, there will be another field appears named "change base day greater than" to select the max days. When the defined max days exceed, the system will automatically switch the calculation from Basic to gross salary as a base. This may be useful only in some exceptional cases. |
<br/>
<br/>

