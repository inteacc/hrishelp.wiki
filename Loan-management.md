# OVERVIEW
The loan management process here is applicable to both loans related to loans and advances from the company by an employee as well as loans from employee funds (Provident fund, Gratuity fund, DPS fund..) by a member of the fund.

Loan Application and Account overview

<img width="1084" alt="image" src="https://github.com/user-attachments/assets/716b79aa-9b67-48f0-a4db-d4256b3cf4d9" />

 
# 1.0 LOAN TYPE
Loan type is user definable where you have options to design different loan products and manage the life-cycle e.g. charging interest, number of installments, amount of loan, eligibility etc.

Each loan may optionally have criteria for entitlements which is also user-definable.

<img width="1443" alt="image" src="https://github.com/user-attachments/assets/7193ae7f-3853-4142-90db-c9c7956d99c9" />


## 1.1 Loan Type fields (Attributes)
There are the following built-in criteria that user can consider while configuring the loan type criteria:

### Loan Type Configuration Field Documentation

| No. | Field Label                          | Data Type        | Description |
|-----|--------------------------------------|------------------|-------------|
| 1   | Loan type code                       | Text             | Unique short code to identify the loan type (e.g., SPL for Special Loan). |
| 2   | Loan type name                       | Dropdown/Text    | Descriptive name for the loan type (e.g., Housing Loan). |
| 3   | Loan category                        | Dropdown         | Loan classification. <br>**Enum: `LoanCategory`** — `PF loan(10)`, `Payroll loan(20)` |
| 4   | Allowance loan deduct                | Dropdown (LOV)   | Allowance used to deduct loan installments from salary. |
| 5   | Control account                      | Dropdown (LOV)   | GL account used for accounting the loan. |
| 6   | Charge interest                      | Checkbox         | Indicates if the loan accrues interest. |
| 7   | Rate of interest                     | Numeric (Decimal)| Interest rate (%) to be charged if interest is enabled. |
| 8   | Restrict multiple loan same type     | Checkbox         | Prevents taking another loan of the same type concurrently. |
| 9   | Restrict new loan after early close  | Numeric          | Months to wait before new loan after early closure. |
| 10  | Restrict new loan after months regular payment | Numeric | Minimum months of regular payment before reapplying. |
| 11  | Loan amount rule                     | Dropdown         | Rule for calculating loan amount. <br>**Enum: `LoanAmountRule`** — `No limit(10)`, `Max amount(20)`, `Fixed amount(30)`, `Max sum of gross salary and job length fund balance criteria(40)`, `Max of PF own cont or gross salary whichever is higher(50)` |
| 12  | Installment no rule                  | Dropdown         | Rule to determine allowed number of installments. <br>**Enum: `InstallmentNoRule`** — `No limit(10)`, `Fixed installment no(20)`, `Max installment no(30)` |
| 13  | Maximum no. of installments          | Numeric          | The maximum number of installments allowed. |
| 14  | Installment amt rule                 | Dropdown         | Rule to determine installment amount. <br>**Enum: `InstallmentAmtRule`** — `No limit(10)`, `Fixed installment amount(20)`, `Max installment amt percent of gross salary(30)`, `Max installment amt percent of gross salary all loan exposure(40)`, `Max installment amt percent of gross salary all loan and dps exposure(50)` |
| 15  | Tot. instal. amt. % on gross salary  | Numeric          | Total allowable installment % on gross salary. |
| 16  | Loan appr validity days              | Numeric          | Number of days loan approval remains valid. |
| 17  | First install due mon                | Numeric (1–12)   | Month number for first installment due. |
| 18  | Spl allow rule                       | Dropdown (LOV)   | Rule defining special allowances applicable to this loan. |
| 19  | Limit in job tenure                  | Checkbox         | Restricts eligibility based on employee's job tenure. |
| 20  | Include total loan exposure          | Checkbox         | Considers employee’s overall outstanding loan balance when applying this loan rule. |
| 21  | Loan agr template code               | Text             | Code referencing the document template for agreement. |
| 22  | Workflow                             | Dropdown (LOV)   | Workflow process for approval and disbursement. |
| 23  | Doc attachment mandatory             | Checkbox         | Indicates if document attachment is compulsory. |
| 24  | Inactive                             | Checkbox         | Marks loan type as inactive/unavailable. |
| 25  | Loan info                            | Text Area        | Additional notes or remarks about the loan type. |
| 26  | Show previous app info               | Checkbox         | Allows users to view previous loan application details. |
| 27  | Valid from                           | Date Picker      | Start date of loan type availability. |
| 28  | Valid to                             | Date Picker      | End date after which the loan type will expire. |


Additional options in Loan Type for configuration:

<img width="1403" height="318" alt="image" src="https://github.com/user-attachments/assets/1b5d4370-5ea9-41dc-8be3-020adb1df066" />


<img width="988" alt="image" src="https://github.com/user-attachments/assets/a34a47c7-9c17-4102-a75b-b1500341fc89" />

## 1.2 Criteria and rules:

| No. | Loan Criteria Name                     | Value | Description |
|-----|----------------------------------------|--------|-------------|
| 1   | Job confirmed                          | 1      | Employment must be confirmed. |
| 2   | Minimum length of service              | N      | Employee must complete the minimum number of months in service. |
| 3   | Permanent employee                     | 1      | Employee must have permanent status. |
| 4   | Retirement date as max period          | N      | Loan period must not exceed the number of months left until retirement. |
| 5   | PF member                              | 1      | Must be a member of the Provident Fund. |
| 6   | Months gross salary amount             | N      | Monthly gross salary must meet or exceed the defined value. |
| 7   | Months basic salary amount             | N      | Monthly basic salary must meet or exceed the defined value. |
| 8   | Monthly instal max percent house rent  | N      | Maximum allowed installment must be under the given percentage of house rent. |
| 9   | Not suspended                          | 1      | Employee must not be currently suspended. |
| 10  | Not on leave without pay               | 1      | Employee must not be on leave without pay. |


<img width="1303" alt="image" src="https://github.com/user-attachments/assets/c54f79e3-b00e-4626-a3cf-e46b6df564a9" />

In order to control which leave types can be off-set with the loan-type being configured, maintain the list here. Beyond the list, the system, will not allow merging any other loan type.


<img width="1322" alt="image" src="https://github.com/user-attachments/assets/b14b2471-0d95-4894-9c65-a8a49c6c2cdb" />




## 1.3 First Installment due date
You can set the first installment will be due in days from the date when it was paid

### Automatic cancellation of approved loan application
A background job can be set and upon execution, the approved loan applications will be cancelled if the predefined nax days has been over. 

<img width="1755" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/10d7e5d2-24ea-463f-9900-7f0c7d972f43">


## 1.4 Loan interest
If the loan is interest bearing, check the option and update the interest rate in the loan type screen. This process is only applicable to newly created loan type. 

<img width="1449" alt="image" src="https://github.com/user-attachments/assets/d099c839-3a1b-457b-8c49-168a441c6db3" />

When the loan type is approved, the loan type data becomes noneditable.

Any subsequent changes in loan interest is managed through specific process as explained in section 11.0


# 2.0 Loan profile
Company policy to define loan profiles that include attributes of loan like interest bearing or not, rate of interest, if there is any criteria to be fulfilled to get the loan, etc.


# 3.0 Loan application
* Fund loan: The loan applications can be created and submitted by the employee online or by the HR team for the employees.
* Payroll loan: Loan application is processed by HR.

<img width="1215" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/a66be7b3-2283-4664-b1e9-7184fad33d3f">


## 3.1 Loan application by employee
When the loan application is created by the employee, the application will have approval status 'Draft' (i.e. Process State = Draft). When the employee submits for approval, a workflow is triggered. The loan application moves on to the next steps only after approval.


## 3.2 Loan application by HR
The loan application can also be created for an employee by an HR person. In this case, no approval workflow will be necessary. HR person will approve automatically.

## 3.3 Loan application by Loan Admin
The loan application can also be created for an employee by the Admin user. In this case, no approval workflow will be necessary and there will be no criteria/restrictions applied. The HR person will approve automatically.

<img width="275" alt="image" src="https://github.com/user-attachments/assets/284a9d71-ee6e-4c2c-bb47-2bd489c784b0">

## 3.4 Cancellation of approved loan application
Any approved loan application can be cancelled by Loan Admin user if the loan is not disbursed i.e. Loan Account is not created yet for the loan application.

<img width="1265" alt="image" src="https://github.com/user-attachments/assets/2680f982-29fe-463f-ac87-da2ac15fd080" />
 
After the cancellation, the status is chanced.

<img width="1247" alt="image" src="https://github.com/user-attachments/assets/12fa6cfa-4081-44b9-86ee-99666a0fb1d6" />



# 4.0 Loan Payment
Employee funds: Once the loan application is approved, Accounts payable are created automatically and they will be available in the Bank-Cash module's transaction for payment (i.e. Provident fund, gratuity fund, etc.).

<img width="1794" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/52e0c296-f10e-4476-968f-02532440b246">
 
Note that, for payroll loans, there is no direct payment transaction is required (unless it is integrated with the accounting module) unless the Inteacc Accounting module is used. Instead, loan payment information is updated directly in creating the respective loan account by the HR user. 


# 5.0 Loan Account
* For any payroll loan, the payment info is updated in the loan account manually. Before the payment info is updated, a loan account needs to be created too. For payroll loans (e.g. salary advance), electronic submission of loan applications is not mandatory.

However, the process is very simple and you only need two fields to be updated to complete it while the rest of the fields are updated automatically based on the loan app selected.
 
* For the fund loans, the Loan account is created as well and this payment info is updated completely automatically when the payment is made (and posted).


When any loan account is created (automatic for fund long and manual for a company loan) and approved, the entries are posted into the loanAcct table.

On the other hand, when a salary is processed, the installment deducted from the salary is posted automatically to the loan acct.

<img width="1433" alt="image" src="https://github.com/user-attachments/assets/e512e5bc-fde6-47c5-9b4a-b0c44e6d6e75" />


## 5.1 First installment due date
The first installment due date is automatically calculated by the system based on the following variables:
- Date Paid
- First installment due parameter defined in respective loan type

<img width="1155" alt="image" src="https://github.com/user-attachments/assets/0c2056c9-63fd-4687-86a8-165cff2cd1e9" />



In this example, when the payment date is 31 July which is falling withing August payroll month (In this example the payroll month is from 21 Jun to 20 July). Since the parameter for first installment due is = 1, the first installement due month would be September as below:

<img width="896" alt="image" src="https://github.com/user-attachments/assets/c5fb1243-1e37-448f-a6a9-f6e84cef1651" />

The instalment due date is taken from the last date of the payroll month e.g. 20th in this case.

## 5.2 Payment schedule
Payment schedule is automatically generated when the payment is made or the loan Account is created from approved loan application paid.

## 5.3 Subsidy in payment schedule
Depending on the loan type configuration, subsidy amount is automatically captured by the system when the payment schedule is created. 


# 6.0 Loan account offset
When a new loan is applied for or a new loan account is created, there is an option to merge an existing loan with the new one.

<img width="1317" alt="image" src="https://github.com/user-attachments/assets/eb5b9469-4395-4e98-b4f6-fc3bf2565938">


## 6.1 Loan application and selection of existing loan account to merge.

<img width="1201" alt="image" src="https://github.com/user-attachments/assets/8eed52d6-4f55-43b2-9ab4-0e49ab3e468a">


## 6.2 Loan account and selection of account to merge

When you select an approved loan application for loan disbursement and creation of a loan account, the proposed loan account for merging/offsetting will be loaded automatically and the total loan amount will be the sum of the applied loan amount and the principal balance of the loan account being merged.


<img width="1442" alt="image" src="https://github.com/user-attachments/assets/2176bf5d-9e5d-4a41-942a-842d1e85e10e" />


This can be selected at the time of submitting the loan application or when the loan admin/accounts team creates the loan account by making the disbursement.

When a loan account is merged and the principal balance is offset with the new loan account, if there is any loan installment calculated in payroll but the payroll is not set to "Ready for payment" then the payroll is set to "Calc pending". This calc pending status forces the payroll to be recalculated so that the installment amount provisionally deducted from salary is removed.


# 7.0 Loan installment deductions
Loan installments are automatically deducted from the payroll module. The deduction is based on the deduction date of the installment schedule of the respective loan account. When the salary is processed, any installments falling under the deduction date within the payroll period are deducted automatically. The deduction info is also updated in the installment schedule of LoanAcct.

example:

<img width="1636" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/f08a85f6-3df8-4783-8777-ce21d07b2807">

You may notice above that the amount paid column has the payment status "not paid". Due to the fact that the deduction is updated from payroll which is updating this amount deducted but the status will remain "not paid" until the salary is in "ready for payment" status.

# 8.0 Reschedule installments
Change the deduct date from the rescheduled menu.
There are two different scenarios that can be managed in rescheduling i.e. 
* Change the date of any specific installment as a one-off rescheduling, e.g. move one month's installment to another month for deduction.
* Change the total remaining number of installments. 

## Loan installment deduction Journal from Payroll
The loan deduction in Payroll has accounting integration. With the click of a button, it can be made fully automatic through a nightly background job to process Journals from the payroll module into respective Employee Fund accounts.

<img width="1055" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/80c8cba2-c3e3-47a3-8334-58e02208d7e6">

# 9.0 Repayment of Loan by employee
Loans repayments are generally made by installments (EMI) which is deducted from salary.
However, there are cases when the employee may want to pay outside the payroll that can also be managed here in this loan module.

Here are those scenarios:
* Unpaid loan instalment(s) i.e. Loan Inst Payment
* Payment of loan in lump-sub in advance i.e. Early Settlement

In the event of any early payment or future-dated instalment, the payment must be processed through an Early Settlement Transaction under the ‘Loan ES App’. On the other hand, all payments due on or before the end of the current payroll month are to be collected through "Loan Acct Receipts" transaction.

## 9.1 Loan Acct Receipts
For collection of Current of past due instalments only.

<img width="1245" alt="image" src="https://github.com/user-attachments/assets/fcecc75f-5a01-45d3-aaec-f78090634005" />


## 9.2 Early settlement
Here is the step-by-step process for early settlement:

## For Payroll advances or company loans
1. Early settlement application
1. Approval
1. Early settlement amount receipt (manual update)

When the early settlement application is updated with the received amount (If the payroll is integrated with Accounting systems, this is automated  like the fund accounting process below)
 
## For Funds loans early settlement
1. Early settlement application
1. Approval
1. Bank-cash transactions to receive from members

The Bank-cash transaction is processed by the accounting department and automatically updates the following:
* Early settlement app
* Loan account and installment payment schedule

Early settlement can be -
* Full settlement
* Partial - Lump sum payment

When you enter the amount, the system is intelligent enough to determine whether it is a partial or full payment.

<img width="1447" alt="image" src="https://github.com/user-attachments/assets/b5805678-9986-49ea-b301-645be85640de" />

For example, in the image above, the settlement is a full payment. On the other hand, if the payment amount proposed is smaller than teh balance amount then system will automatically change the settlement type to "Lump Sum Payment" as you can see in the image below:

<img width="1442" alt="image" src="https://github.com/user-attachments/assets/6f89fc3c-d5c2-4bbc-ab26-bb23df6c23dd" />

In case of lump-sum payment, the system will give you option to select the number of installments, if you want to reduce, new instalment amount and next deduction date i.e. next payroll end date.

<img width="1436" alt="image" src="https://github.com/user-attachments/assets/81e20bfd-bc5d-43d2-953f-b2794560649f" />
 
If there is any early settlement application is processed during the payroll processing cycle, the following rules are applied:

### 9.2.1 Full payment
All unpaid installments will be included. In case of any salary on-hold existing for the employee, the amount locked in the respective salary will be included in the final settlement amount and the on-hold salary will be flagged as "Recalc required" with a colour code.

When the on-hold salary is recalculated, the installment amount will be removed from salary deduction. Same to the DPS installements.

## 9.2.2 Partial payment
If the payment is made after the installment due date, the installment prior to the last payroll end date will remain unchanged and only instalments afterwards will be changed according to the new EMI


# 10.0 Employee transfer and Transfer of loan
When an employee is transferred from one company to another within the group, corresponding fund membership and loans are also transferred. This transfer of funds and loans happens automatically when the transfer is approved and posted to the employee profile. The following actions are executed:

- Create FundMemTransfer
- Create fund membership for the new company funds
- Close membership of current funds (move to closing in progress)
- Close loanAcct of current fund/company
- Create loanAcct of new fund/company with the remaining principal amount and number of instalments outstanding 


# 11.0 WRITE-OFF LOAN ACCOUNT

Menu path: LOAN > Write off
Select the employee for which a loan account to be written off. Then from the Loan Acct field, select respective loan account, write-off amount etc. and save.

<img width="1445" alt="image" src="https://github.com/user-attachments/assets/6ff720d2-93c6-48a3-ae5c-cec498c5d62e" />

This is a Loan Admin transaction. The approval will be special only (outside the system, manual) which will be updated by the loan admin.


# 12.0 LOAN INTEREST AND CALCULATION OF EMI

## 12.1 Loan Interest
Loan can be defined as interest bearing or non-interest bearing. Interest rate is defined in "Loan Type". When loan account is created after disbursement of loan, the EMI is calculated based on the interest rate defined and installment payment schedule is established. 

## 12.2 Loan interest rate and approval
When a Loan type is approved (by finance in general), the interest rate of loan type in upper side of the screen is used to update interest rate table in the bottom of the screen as follows:

<img width="1447" alt="image" src="https://github.com/user-attachments/assets/6d524686-b2c2-4e5a-9fe7-fc79115cdcd4" />


## 12.3 Change in interest rate
Interest rate can be changed in this system. There are two different ways this can be managed:

a) Creating a new Loan Type under the same "loan type name" with a different rate of interest and manage the effective dates to automatically disappear from selection after the effective date. This helps all existing loan accounts remained at the old rate while new applications are applied in the new rate.

b) Change the interest rate without creating a new loan type. This gives an option to apply changes in interest rate to even existing loan accounts. Therefore, EMI is recalculated from the current month's effective date.

Path: Loan Management > Loan Type Int Rates

<img width="1270" alt="image" src="https://github.com/user-attachments/assets/13b17b6f-321e-4097-9677-6930306aac85" />

Detail screen to create new loan rate:

<img width="1270" alt="image" src="https://github.com/user-attachments/assets/c82f1493-6dd3-40f6-b258-89bc9f51d9b3" />


## 12.4 Automatic application of new rates
In order to apply the new rate to any new application (including in the process) as well as applying the new interest rate to existing loan accounts, if applicable, there is an option in Quartz scheduler in order to schedule the background job.

<img width="1018" alt="image" src="https://github.com/user-attachments/assets/39d8ff02-a830-4093-9a9d-71c53111b3f9" />
 
After this job run, the main field of interest rate in Loan Type screen will be updated with the effective rate.

<img width="1451" alt="image" src="https://github.com/user-attachments/assets/78253a62-6f09-4c80-8258-dcc37cce05d9" />

And the table of interest rates within Loan Type will also show the rates created.

## 12.5 Recalculated loan installment schedule
After the loan interest rate is processed/posted, the respective loan account shows the updated installment amounts in respective loan account schedule.
 

## 12.6 Interest calculation method

# Loan Interest Calculation – Application Logic

This application calculates loan interest using a **daily basis simple interest method**.  
The same logic is applied consistently for:

- Regular loan instalment interest
- Additional interest for overdue instalments

---

## 1. Interest Calculation Method

The system uses **simple daily interest**, calculated as:


Interest = Principal × (Annual Interest Rate / 100) × (Number of Days / 365)


### Key Characteristics
- Interest is calculated **per day**
- A **365-day year** is used
- Interest is **simple**, not compounded
- Amount is rounded to **2 decimal places**
- Interest is calculated **only for the actual number of days**

---

## 2. Regular Loan Instalment Interest

### How it works
For each loan instalment, interest is calculated based on:
- Outstanding principal amount
- Applicable annual interest rate
- Number of days in the instalment period

### Example

| Item | Value |
|------|------:|
| Principal Amount | 100,000 |
| Annual Interest Rate | 12% |
| Instalment Period | 30 days |

**Calculation:**


Interest = 100,000 × 12% × (30 / 365)
= 986.30


---

## 3. Additional Interest for Overdue Instalments

When a loan instalment is **paid after its due date**, the system calculates **additional interest** for the overdue period using the **same daily interest method**.

### When overdue interest applies
- Payment date is **after** the due date
- Principal amount is greater than zero
- Interest rate is greater than zero

If the instalment is paid **on or before** the due date, **no overdue interest is charged**.

---

### Overdue Interest Calculation Logic



Overdue Days = Payment Date − Due Date
Additional Interest =
Overdue Principal × (Annual Interest Rate / 100) × (Overdue Days / 365)


> Interest starts accruing **from the day after the due date** up to the payment date.

---

### Overdue Interest Example

| Item | Value |
|------|------:|
| Overdue Principal | 50,000 |
| Annual Interest Rate | 12% |
| Due Date | 10 January |
| Payment Date | 20 January |
| Overdue Days | 10 days |

**Calculation:**



Additional Interest =
50,000 × 12% × (10 / 365)
= 164.38



---

## 4. Special Conditions & Safeguards

The system returns **zero interest** when:

- Due date is not available
- Payment date is not available
- Payment is made on or before the due date
- Principal amount ≤ 0
- Interest rate ≤ 0

This ensures:
- No incorrect interest accrual
- No runtime errors
- Financial accuracy and audit safety

---

## 5. Consistency Across Loan Module

- Same daily interest logic used everywhere
- Same day-count convention
- Same rounding rules
- Same handling of null or invalid data

This guarantees **consistent and predictable loan calculations** across:
- Instalments
- Overdue penalties
- Rescheduled loans
- Loan closures

---

## Summary

- Daily simple interest
- 365-day basis
- Interest charged only for actual days
- Overdue interest applies only after due date
- Null-safe and audit-friendly




# 13.0 Workflow
Workflow is optional implementation. When implemented, you may choose one of 3 different options:

1) Simple workflow option
2) Workflow by workflow group
3) Workflow by leave type

## 13.1 Simple workflow option
Simply create a workflow with WFCategory "Leave application". This will automatically activate the workflow in leave application process.

<img width="2048" alt="image" src="https://github.com/user-attachments/assets/a7b2d04f-ad05-4431-bde9-f8fe5c90dd3a">

## 13.2 Workflow by workflow group
If you have a complex organization with a need for different workflow by employee group, then you can use this option. The workflow group contains a group of different workflow e.g. workflow for leave, loan etc., and the workflow group is assigned at the employee level.

<img width="1286" alt="image" src="https://github.com/user-attachments/assets/46fb6594-8394-449b-a205-592d7c176848">


## 13.3 Workflow by Loan Type
When your organization needs a more granular level of assigning approvers by loan type, use this option. In this option, you can define workflow by "loan type".

<img width="2029" alt="image" src="https://github.com/user-attachments/assets/ac361c4e-6120-44fc-8d55-9901601f2c5f">

This field is optional. When you select, the respective leave type will use the selected workflow. If kept empty, the system will automatically use the leave workflow available.
