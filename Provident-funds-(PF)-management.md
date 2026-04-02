# Fund category
Employee funds could be either of the following categories -
* Provident fund
* Gratuity fund
* DPS fund

# 1.0 Fund profile and contribution rules
Different rules are defined for each fund created which is applicable to all the members equally.
There are different rules and parameters configured like..

- Contributory: This indicates whether the contribution to the fund is made by the employer or not and obviously, "contributory" indicates the fund is contributed by the employer in addition to the fact that it is also contributed by the employees at the same rate. 
- Contribution percent: The percentage (%) indicates, the percentage of basic salary contributed by each enployee member.
- Control account: This registers a set of GL Accounts in order to prepare journals automatically.
- Company: The company field registers the company, related to the fund


# 2.0 Membership Management
Membership can be managed automatically as well as manually.

## 2.1 Membership - automatic mode
Here is step by step configuration to enable automatic creation of membership:
* Update Fund rule
* Update membership exceptions
* Schedule Cron job

### 2.1.1 Update fund rule
Defined in the [fund rule](https://github.com/inteacc/hrishelp/wiki/Provident-funds-(PF)-management#42-eligibility)

### 2.1.2 Update membership exceptions

Here you can make exceptions to the rule for 
* Anyone not interested to be a PF member can confirmed to PF admin who will update the information database.
* Anyone who is defined to be member with effective date different from the Fund rule defined. This process will bypass eligibility except the employee category eligible.

<img width="1463" alt="image" src="https://github.com/user-attachments/assets/9c35c46e-8fb7-4178-95e5-c3d1221b87f6" />

### 2.1.3 Schedule Quartz (cron) job
Schedule the job, generally scheduled to run at night. Use the following job class to schedule:

<img width="1007" alt="image" src="https://github.com/user-attachments/assets/a380d44d-e879-496d-8ace-de9b33edd8d6" />

You can also run it manually if needed.


## 2.2 Membership - manual mode

From the membership screen select the Employee fund (1) Existing and new employees (non-members) will be displayed automatically upon selection of the employee fund on your left-hand side table as they are new employees. You can select one or more employees and then click on "Add to member" (2). This will prompt a small window to input the Date of membership (3). After you enter the membership date, the system will automatically create workflow approval for the selected employees for membership.
 
<img width="1697" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/22c6d223-279a-474c-a43c-584add4aeee8">

## 2.3 Membership - Approval
In order to approve the PF membership, create workflow as defined in the workflow documentation with the following attributes:

## 2.4 Upload membership
This option is to upload new member when the approval is completed  offline i.e. without a workflow. Therefore, the employees uploaded as new members will have Active membership and the Process State will be APPROVED by default.

In order to upload, first download the template by clicking on the excel download option.
<img width="1273" alt="image" src="https://github.com/user-attachments/assets/833a319f-3112-4b4e-8de4-5896d73d29c3" />

Once the template is populated with valid and confirmed members, you may upload them using the upload button.

## 2.5 Membership transfer
Membership is transferred only when the employee is transferred from one company to another within the same group. This is triggered automatically when a transfer is posted to the respective employee profile.

## 2.6 Withdrawal of membership
A fund membership can be voluntarily withdrawn or terminated by the management or will be closed at the time of separation of the employee from the company.


### 2.6.1 Partial withdrawal
Provident fund can be withdrawn partially as follows which will be taken into consideration when the profit is distributed. This withdrawal is one way transaction, can't be returned to the trustee account anymore.

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/b5e3c5d8-60be-4fca-a292-a4a14f87bfe2">


### 2.6.2 Permanent withdrawal
The members can optionally withdraw their own membership. This is permanent, can not be revoked.

<img width="1765" alt="image" src="https://github.com/user-attachments/assets/dfb054cf-337e-49bc-8f37-974e48226415">

### 2.6.3 Approval

<img width="1767" alt="image" src="https://github.com/user-attachments/assets/1d67b698-ce31-41ff-b8bf-e6c76ee7ee99">

After the membership withdrawal (partial or full) is approved, Final settlement will be generated automatically and let accounts department process the payments. 


### 2.6.4 Loan account when membership withdrawn
When the membership withdraw or separation is approved the member's related PF loan accounts are also updated with the following status:
1) The principal loan amount balance is taken into final settlement account
2) The loan account(s) status is changed to "Fully paid and closed".

<img width="916" alt="image" src="https://github.com/user-attachments/assets/e049afd2-d279-4c3a-b13e-4803e2175179" />


## 2.7 Membership on hold or un-hold
For any special reasons (e.g. employee on suspension) the membership of the employee can be on-hold.

### Impact on payroll and deduction of PF contribution.
When any membership is in "on-hold" status, PF contribution will be stopped and it will be started after the member status is "Active".


<img width="1009" alt="image" src="https://github.com/user-attachments/assets/521a7950-407e-4b21-ba29-4469d9994a52" />

When Posted, the membership hold becomes effective and the member status becomes "on-hold".

<img width="1072" alt="image" src="https://github.com/user-attachments/assets/59cf18df-c1b9-4383-85e1-333ecfb385b9">


If you select the on-hold as secondment, the employer's contribution will continue even the membership is on-hold.


### 2.7.1 Unhold
When the membership needs to be resumed to be active, somply select the on-hold member(s) and click "Post unhold". This will unhold the member and the status of the member will become "Active".

<img width="1079" alt="image" src="https://github.com/user-attachments/assets/670958e3-4d3f-4808-b910-295e17587086">

## 2.8 Member Account Opening Balance

Process overview:

<img width="1123" alt="image" src="https://github.com/user-attachments/assets/a9f785fd-0179-4613-97f4-93291a7ecdc5" />



# 3.0 Fund rule


## 3.2 Eligibility
The automatic member creation process will follow the rules defined in the fund rule as below:

<img width="1237" alt="image" src="https://github.com/user-attachments/assets/87d631c0-eb0e-4a16-bd6d-1c588a5d56d7" />



# 4.0 Contribution of the funds
The funds can be defined (user-definable) as contributory or non-contributory. In both cases, the employees contribute to the fund which is typically deducted from salary in the Payroll module. In the case of contributory funds, the employer also contributes (typically an equivalent amount). The deduction of contribution from salary is automatically done at the time of calculating the member's salary. 

<img width="1686" alt="image" src="https://github.com/user-attachments/assets/6ae3ee38-8abe-4148-9567-edafdd17f3b6" />

### Payroll interface journals
The deduction and fund loan recovery data is interfaced with members' accounts of the fund electronically with a "One-click" process that updates 
- Members' Account detail
- Member account balance
- Journal entry for the Fund accounts

This interface from Payroll module updates can be done in different ways:
1. Nightly job schedule (fully automatic)
2. One-click process from the Journal screen
3. One-click process from the Member Acct detail screen

The payroll interface journal will be created once the salary payscale payroll "payment" has been created as the prerequisite.

<img width="1137" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/2951b533-2ac8-4670-acee-3fab811e4c34">
<br/>
<br/>
The same Interface journal can be generated from the member account detail screen.
<br/>
<img width="576" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/eca17810-9034-49d6-9ddd-a99604d4f067">

The rule of contribution is defined in the respective fund's profile.

# 5.0 Final settlement
A Member's account is finally settled due to the following events:
- The member is separated from the company 
- The member has voluntarily withdrawn his/her membership from the fund

As explained in the [organization module](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management#61-automatic-initiations-of-the-final-settlement) when and how is it generation; the final settlement of the provident fund, and gratuity fund is triggered when a separation of employees is approved.

The fund rule of the respective fund drives the entitlement and amount of benefits the employee will get.


# 6.0 Investment

Investment has two steps - 
1. Bank-Cash entry for the investment made
1. Creation of the investment account

When the invest entry (step 1 above) is approved, the corresponding investment account (step 2 above) is created automatically by the system i.e. for end users, it is only one step (1). 

<img width="1180" alt="image" src="https://github.com/user-attachments/assets/4606cd30-7e08-4e74-9511-6156f7acf139" />



## 6.1 Investment types


### 1. Basic Identification & Category Table

| Field Name | Value/Options | Explanation |
| :--- | :--- | :--- |
| **Name** | `FDR` (Editable) | The common or display name for this investment product type. |
| **Investment Category** | `Bsp`, **`Fdr`** (Selected), `Bond` | Classifies the investment type. `FDR` is selected. |
| **Investment Income Category** | **`Fixed`** (Selected), `Variable rate`, `Market linked`, `Zero coupon` | Defines how the income/return is calculated. `Fixed` means the interest rate is set and does not change. |
| **Fixed Tenure** | (Checked) | Indicates the investment has a set maturity period (e.g., 6 months, 1 year, 5 years). |

### 2. Provision & Income Frequency Table

| Field Name | Value/Options | Explanation |
| :--- | :--- | :--- |
| **Provision Frequency** | `None`, `Monthly`, `Quarterly`, `Yearly` | How often the accrued income (interest) is calculated and recorded in the accounts (provisioned). |

### 3. Tax and Deduction Table

| Field Name | Value/Options | Explanation |
| :--- | :--- | :--- |
| **Tds applicable** | (Checked) | **TDS (Tax Deducted at Source)** means the system must account for withholding tax on the investment income. |
| **Withhold tax** | **`Income tax at source`** | Specifies the type of withholding tax to be applied. |
| **AIT Deduction Percent** | **`10.00`** (Editable) | The percentage rate for the **Advance Income Tax (AIT)** or withholding tax that will be deducted from the income (10%). |

### 4. Accounting Integration (GL Codes) Table


| Field Name | GL Account Selected | GL Account Number | Explanation |
| :--- | :--- | :--- | :--- |
| **Account** | `Investment - FDR` | `3050` | The GL account used to record the **principal balance** of the investment (an asset account). |
| **Account income** | `Interest income from investment` | `4050` | The GL account used to record the **recognized income/interest** earned on the investment (a revenue account). |
| **Account exp and charge** | `Bank fees and charges` | `6650` | The GL account used to record any **expenses or fees** associated with the investment (an expense account). |
| **Account income ar** | `Interest income receivable` | `3060` | The GL account used to record **accrued income** that has been earned but not yet received (an asset/receivable account). |


## 6.2 Interest / profit provision
The rule is mainly defined in Investment type. Interest rate is defined in each of the investments.

The interest or profit is provisioned based on the rule defined. Here is how provision works:


### Investment Interest — Provision & Settlement Rules

| Topic | Rule |
|------|------|
| **Scope** | Only investments with `approved = true` and `investmentEncashed IS NULL or = false`, filtered by `employeeFundProfile.id`. |
| **Start date** | `lastInterestProvisionDate + 1 day` if present; otherwise `effectiveDate`. |
| **End date (provision run)** | End date of the fund’s `FinancialPeriod` containing the input date, capped by `maturityDate`. |
| **AIT rate source** | **InvestmentType** only: use `tdsApplicable` + `aitDeductionPercent`. If not applicable/blank → 0%. |
| **Journal style selector** | `EmployeeFundProfile.investmentIncomeNetOfAit` controls **net-vs-gross** behavior at provision time only. |
| **Provisioning** | Monthly loop, Actual/365, using rate ranges (`InvestInterestRate`) → default → header `ratePerYear`. |
| **Compounding** | If enabled by rule, **only the net interest** is capitalized into principal (AIT is never capitalized). |
| **Provision — when `investmentIncomeNetOfAit = true`** | **DR** `AccountIncomeAr` = *net*; **CR** `AccountIncome` = *net*; **DR/CR** `AIT_PROVISION` (same amount) for trace/log (zero net effect). |
| **Provision — when `investmentIncomeNetOfAit = false`** | **DR** `AccountIncomeAr` = *gross*; **CR** `AccountIncome` = *net*; **CR** `AIT_PROVISION` = *tax*. |
| **Settlement** | 1) **Reverse all PROVISIONAL** entries (AR, Income, AIT Provision) as ACTUAL lines (exact opposite). 2) Post **ACTUAL** only: **DR** `AccountIncomeAr` = *gross*; **CR** `AccountIncome` = *gross*; **CR** `AIT_PAYABLE` = *tax*; mark investment **encashed**. |
| **GL account sources** | `AccountIncomeAr` / `AccountIncome` from **InvestmentType**. `AIT_PROVISION` and `AIT_PAYABLE` from the fund profile’s **ControlAccount → ControlAccountLine** by `ControlAcctCategory`. |
| **Stamping** | Every posting date resolves `FinancialPeriod/Year` via `getFinancialPeriodFromDateFund(fundId, postingDate)` and stores it on the Investment; `lastInterestProvisionDate` is advanced accordingly. |



## Interest & AIT Rules by Configuration Level

| Level | Configuration Source | Key Fields / Controls | Purpose / Effect | Scope of Influence |
|--------|----------------------|------------------------|------------------|--------------------|
| **Fund Profile** (`EmployeeFundProfile`) | *Entity: `hmd_EmployeeFundProfile`* | - `investmentIncomeNetOfAit` (Boolean)<br>– `controlAccount` → `ControlAccountLine` with:<br> • `AIT_PROVISION`<br> • `AIT_PAYABLE` | - Defines whether **interest provisioning** is recorded **net of AIT** (true) or **gross** (false).<br>- Provides AIT-related GL accounts:<br> • `AIT_PROVISION` used during *provision* posting.<br> • `AIT_PAYABLE` used during *settlement* posting. | Governs **journal posting behavior** — determines how AIT is booked in provision/settlement. |
| **Investment Type** (`InvestmentType`) | *Entity: `fund_InvestmentType`* | - `provisionFrequency` (`Monthly`, `Quarterly`, `Yearly`)<br>– `investIncomeCategory` (`Fixed`, `Variable rate`, `Market linked`, `Zero coupon`)<br>– `tdsApplicable` (Boolean)<br>– `aitDeductionPercent` (Decimal %)<br>– `accountIncomeAr`, `accountIncome`, `accountExpAndCharge` | - Defines how interest is **calculated** and **posted**:<br> • Determines how often to accrue (`Monthly`, `Quarterly`, etc.).<br> • Decides method (e.g. skip provision if `Market linked`).<br> • Defines AIT % rate applied to gross interest (when `tdsApplicable = true`).<br> • Provides **posting accounts** for interest AR and income. | Governs **interest computation frequency**, **AIT % rate**, and **posting accounts** for all investments of that type. |
| **Investment** (`Investment`) | *Entity: `fund_Investment`* | - `principalAmt`<br>– `effectiveDate`<br>– `maturityDate`<br>– `ratePerYear`<br>– `investInterestRate` (child list with effective ranges)<br>– `lastInterestProvisionDate` | - Holds the **actual principal** and **interest rate schedule** used for computation.<br> • Monthly interest = *Principal × (Rate% ÷ 100) × (Days ÷ 365)*.<br> • Rate resolved from: (1) matching range in `InvestInterestRate`, (2) default rate, else (3) `ratePerYear`.<br>- Tracks last provision date to continue accrual sequentially.<br>- Provides actual *status flags* (`approved`, `investmentEncashed`). | Governs **when** and **how much** interest is calculated and prevents double-provisioning for already accrued periods. |

---

## Combined Interest & AIT Calculation Logic

| Step | Logic | Data Source |
|------|--------|--------------|
| 1️⃣ **Determine Applicable Rate** | If an `InvestInterestRate` range matches the month, use that; otherwise, fall back to `ratePerYear`. | Investment-level rate ranges |
| 2️⃣ **Compute Monthly Gross Interest** | `Gross = Principal × (AnnualRate% / 100) × (DaysInMonth / 365)` | Investment principal + rate |
| 3️⃣ **Compute AIT Amount** | If `tdsApplicable = true` and `aitDeductionPercent > 0`, then `AIT = Gross × (AIT% / 100)`. | InvestmentType |
| 4️⃣ **Compute Net Interest** | `Net = Gross − AIT` | Derived from InvestmentType |
| 5️⃣ **Journal Rule (Fund Profile)** | If `investmentIncomeNetOfAit = true`: post AR/Income = net, plus DR/CR pair for AIT provision (zero net).<br>If `false`: post AR gross, Income net, CR AIT provision = tax. | EmployeeFundProfile |
| 6️⃣ **Compounding Rule** | If compounding applies, **add only net** interest (no AIT) to principal. | InvestmentType (future extension) |
| 7️⃣ **Settlement Rule** | Reverse all provisional entries and post actuals: DR AR gross, CR Income gross, CR AIT Payable tax. | All levels combined |

---

## Example Summary — FDR Investment

| Attribute | Source | Value | Applied Effect |
|------------|---------|--------|----------------|
| **Principal Amt** | Investment | 5,000,000.00 | Base for interest calculation |
| **Interest Rate** | InvestmentType (FDR, Fixed) | 6.50% | Applied to principal |
| **AIT Applicable** | InvestmentType | Yes | Enables 10% deduction |
| **AIT Deduction %** | InvestmentType | 10.00% | Used in tax calculation |
| **Net of AIT** | Fund Profile (PF Provident Fund) | False | Post AR = gross, Income = net, CR AIT Provision |
| **Provision Frequency** | InvestmentType | Monthly | Accrues monthly (Actual/365) |
| **Interest for 31-day month** | Derived | 27,602.74 | Matches periods 1,2,4 |
| **Interest for 30-day month** | Derived | 26,712.33 | Matches periods 3,5 |
| **AIT Amount (expected)** | Derived | 2,760.27 or 2,671.23 | 10% of monthly interest |

---

✅ **Summary**
- **InvestmentType** drives the *rate*, *frequency*, and *AIT %*.
- **Investment** provides *principal, dates, and dynamic rate ranges*.
- **Fund Profile** controls *posting behavior* (net/gross) and *AIT-related accounts*.
- The system ensures monthly provision consistency (Actual/365) and proper AIT handling across provisioning and settlement.



### Investment renewal
When renewed, the interest rate is updated so that the interest can be calculated accurately with relevant rates for the periods.

## 6.3 Interim interest or dividend receipts


<img width="1252" alt="image" src="https://github.com/user-attachments/assets/694825b1-2390-4d43-92a3-3f21df643b62" />


When approved, the following accounting entries are posted automatically:

1) Previously booked investment income provision is reversed

<img width="1258" alt="image" src="https://github.com/user-attachments/assets/e3571bda-c383-4e07-8bbb-60ad7cf9a6ad" />

2) Income is credited with the amount received

<img width="1235" alt="image" src="https://github.com/user-attachments/assets/4cc1ff54-ea4d-43bf-a583-df336cb09615" />


## 6.4 Investment encashment

### 6.4.1 Overview

The Investment Encashment process allows users to:

* Encash an investment (maturity or early withdrawal)
* Calculate receivable amount (Principal + Interest − Tax)
* Automatically generate:
> * Income entries (provision reversal + actual income)
> * Settlement journal (Bank vs Receivable)
* Post transactions into Trust GL

### 6.4.2 Key Concept

The system separates accounting into two parts:

1. Income Side (Automatic)

Handled via: InvestIncomeDetail

Includes:

* Provisional income (earlier)
* Provision reversal (during encashment)
* Actual income recognition
* Tax deduction


2. Settlement Side (Encashment)

Handled via: InvestEncashJournal


Entries:

* Dr Bank / Cash
* Cr Receivable


When to Use

Use Investment Encashment when:

* Investment reaches maturity
* Investment is liquidated early
* Final proceeds are received


Navigation: Fund → Investment → Investment Encashment


### 6.4.3 Step-by-Step Process

#### Step 1: Create New Encashment
* Click Create
* Select:
> * Employee Fund Profile
> * Investment

#### Step 2: Auto-Filled Data

System automatically populates:

* Principal Amount
* Bank/Cash Account
* Investment Type
* Rate and other details


#### Step 3: Calculate Amounts

System calculates:

Receivable Amount = Principal + Interest − Tax
Amount Received   = Receivable Amount

#### Step 4: Verify Values

<html><head></head><body>
Field | Description
-- | --
Principal | Original investment
Interest | Calculated income
Tax | TDS/VAT deduction
Amount Received | Final settlement

</body></html>


#### Step 5: Save and approve
When saved and approved. The encashment status is changed and related journals are processed. However, the application also checks if there is any unapproved provision/entries in investment income details screen. The system will restrict encashment approval until unaproved provisions are cleared. This prevents accurate reversal of provisions when actual interest/profit is booked in accounts.

<img width="1266" alt="image" src="https://github.com/user-attachments/assets/423c1dde-a715-40a9-9a42-965242e22b10" />


## 6.4.4 What Happens on Approval

After approval, system performs:

1. Investment Update
Marks investment as Encashed

2. Income Processing

System automatically:

A. Reverses provisional income
BookingType: PROVISION_REVERSAL
B. Records actual income
BookingType: ACTUAL


3. Settlement Journal Creation

Journal created:

Dr Bank / Cash        → Amount Received
Cr Receivable         → Amount Received

4. Trust GL Posting

System posts to:

Trust GL (TrustGlTranDetail)

From:

InvestEncashJournal


### 6.4.5 Data Flow Summary

Encashment Approved
        ↓
Reverse Provisional Income
        ↓
Create Actual Income Entries
        ↓
Create Settlement Journal
        ↓
Post to Trust GL


5. Accounting: 
Income side
Dr Income Receivable (old)
Cr Income

Reversed:

Dr Income
Cr Income Receivable

Actual:

Dr Income Receivable 10,000
Cr Income            10,000

Tax:

Dr Tax Expense 2,000
Cr Income Receivable 2,000


Settlement side:
Dr Bank / Cash 108,000
Cr Receivable  108,000


# 7.0 Loan

Loan process overview:
<img width="1530" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/517cbe3b-3b56-4e57-be90-dac391c88a07">


## Collection of instalments
The collection of loan instalments is totally automatic based on the loan payment schedule of the respective loan account. The loan instalment collection from Payroll to Employee funds is interfaced into the Fund account. Like in the Contribution of funds, this data can be interfaced in 3 different alternative ways.



# 8.0 Accounts payable
The accounts payable module makes bridge between different transactions and payments by accounts department. For example, when the membership is withdrawn or the membership is closed due to separation, accounts payable is generated automatically when the original document (e.g. membership withdrawal) is approved



Weighted balances are calculated separately for:

- Employee contribution
- Employer contribution

This logic is implemented in:

`InteaccPfProfitDistServiceBean.calculateMemberWeightedContribution()`

---

# 9.0 Profit Distribution

## Table of Contents

- 9.0 Profit Distribution Overview
- 9.1 Member Contribution Structure
- 9.2 Weighted Contribution Calculation
- 9.3 Profit calculation and Periodic Profit Distribution
- 9.4 Posting Profit to Member Accounts
- 9.5 Profit Distribution for Outgoing Members
- 9.6 Final Settlement Calculation
- 9.7 Contribution Entitlement Rules
- 9.8 Employer Contribution Forfeiture
- 9.9 Accounting for Forfeited Contributions
- 9.10 Final Settlement Accounting Entries
- 9.11 Member Ledger Closure
- 9.12 Final Settlement Amount
- 9.13 Membership Closure
- 9.14 Profit Distribution Flow
- 9.15 Example Profit Distribution Calculation

---

# 9.0 Profit Distribution Overview

The Provident Fund module distributes investment profit to members based on their **weighted contribution balance**.

Profit is not allocated simply based on closing balance. Instead, it considers the **balance amount and the duration the balance remained in the fund during the financial year**.

The profit distribution process in the application follows these steps:

1. Member contributions are recorded in the member ledger.
2. Opening balances and current year balances are retrieved.
3. Weighted balances are calculated for employee and employer contributions.
4. The distribution rate is determined.
5. Profit is allocated to each member based on weighted balances.
6. Profit entries are posted to the member ledger.
7. When a member leaves, final settlement profit is calculated.
8. Entitlement rules determine which balances the member receives.
9. Employer contribution may be forfeited depending on membership length.
10. Accounting entries are created.
11. Loans are recovered from settlement if applicable.
12. Member PF balances are reversed.
13. Membership status is updated to separated.

Profit distribution occurs in three situations:

1. Periodic distribution  
2. Annual distribution  
3. Final settlement distribution  

Core principle:

**Profit Share ∝ Weighted Contribution Balance**

---

# 9.1 Member Contribution Structure

Each member maintains two contribution balances.

| Contribution Type | Description |
|---|---|
| Employee Contribution | Deducted from employee salary |
| Employer Contribution | Paid by employer |

Balances are stored in:

- `MemberAcctDetail`
- `MemberAcctBalance`

### Transaction Types

| Transaction | Description |
|---|---|
| FUND_CONT_EMPLOYEE | Employee contribution |
| FUND_CONT_EMPLOYER | Employer contribution |
| FUND_DIVIDEND_EMPLOYEE | Profit allocated to employee contribution |
| FUND_DIVIDEND_EMPLOYER | Profit allocated to employer contribution |
| FUND_FINAL_SETTLE_EMPLOYEE | Settlement reversal employee balance |
| FUND_FINAL_SETTLE_EMPLOYER | Settlement reversal employer balance |

---

# 9.2 Weighted Contribution Calculation

Profit distribution uses **weighted balances**, not simple balances.

Weighted contribution reflects the **time value of contributions during the financial year**.

### Weighted Balance Formula

Weighted Balance = Σ (Balance × Days Held) / 365

### Algorithm


## 9.3 Calculate Total Fund Profit and distribution

### 9.3.1 Profit calculation
Before profit can be distributed to members, the fund must first determine the **total profit earned during the financial period**.

Total fund profit represents the net income generated by the fund’s investments and financial activities after deducting operational expenses. The Profit & :Loss account has been explained in section [Financial Statement](https://github.com/inteacc/hrishelp/wiki/Provident-funds-(PF)-management#111-incomeexpense-and-profit-distribution)

### Total Fund Profit Formula

Total Fund Profit =  

Investment Income  
+ Interest Income  
+ Realized Gains  
− Administrative Expenses  

### Description of Components

| Component | Description |
|---|---|
| Investment Income | Income earned from investments such as bonds, equities, mutual funds, or other financial instruments held by the provident fund. |
| Interest Income | Interest earned on deposits, treasury bills, fixed deposits, or other interest-bearing instruments. |
| Realized Gains | Gains from the sale of investments where the profit has been realized. |
| Administrative Expenses | Operational expenses of managing the provident fund, including administration, management fees, audit fees, and other operating costs. |

### Example Calculation

| Item | Amount |
|---|---|
| Investment Income | 1,000,000 |
| Interest Income | 200,000 |
| Realized Gains | 100,000 |
| Administrative Expenses | (150,000) |
| **Total Fund Profit** | **1,150,000** |

The calculated **Total Fund Profit** represents the profit generated by the fund during the period.

### Determining Distributable Profit

The fund management may choose to distribute all or part of the total profit. The distributable profit is typically converted into a **profit distribution percentage**.

Profit Rate =  
Distributable Profit ÷ Total Weighted Member Balance

This profit rate is then applied to the **weighted contribution balances of each member** to determine the profit allocated to each account.


# 9.3.2 Periodic Profit Distribution

Periodic profit distribution is driven by the entity:

`FundProfitDist`

Member allocation rows are stored in:

`FundProfitDistMem`

### Distribution Process

1. Load active members.
2. Calculate weighted balances.
3. Sum total fund weighted balances.
4. Determine profit rate from distribution header.
5. Allocate employee and employer profit.
6. Save member distribution rows.

### Allocation Formula

Employee Profit = Weighted Employee × Profit Rate  
Employer Profit = Weighted Employer × Profit Rate

---

# 9.4 Posting Profit to Member Accounts

After distribution is approved, profit is posted to member ledger.

Transactions are stored in:

`MemberAcctDetail`

| Transaction | Description |
|---|---|
| FUND_DIVIDEND_EMPLOYEE | Employee profit |
| FUND_DIVIDEND_EMPLOYER | Employer profit |

Balances are updated in:

`MemberAcctBalance`.

---

# 9.5 Profit Distribution for Outgoing Members

When a member leaves the organization, profit must be calculated up to the **settlement effective date**.

Triggered by:

`generateOutgoingMemberFinalSettlementProfitDist()`

Stored in:

`FundProfitDistMemFinalSettle`

## 9.5.1 Steps:

1. Determine settlement date.
2. Calculate weighted balances up to that date.
3. Determine outgoing member profit rate.
4. Calculate employee and employer profit.
5. Store settlement distribution.

## 9.5.2 Profit Rate Determination for Final Settlement

When a member leaves the organization and a **final settlement** is calculated, the system must determine the appropriate profit rate to apply to the member's weighted contribution balance.

The profit rate is determined using the following logic.

### Step 1 — Use the Last Declared Profit Rate

The system first checks whether a **profit distribution has already been declared** for the relevant financial year.

If a declared distribution exists, the **most recent declared profit percentage** is used.

Source table:

| Table | Purpose |
|---|---|
| FundProfitDist | Stores declared profit distribution percentages |

The declared profit percentage is applied to the member’s weighted balances to determine the profit allocated during final settlement.

Profit Allocation =  

Weighted Contribution Balance × Declared Profit %

### Step 2 — Use Historical Profit Rate from Fund Rule

If no declared profit distribution exists for the current financial year, the system uses the **historical profit rate defined in the fund rule**.

Source configuration:

| Table | Purpose |
|---|---|
| FundRule | Stores historical or default profit rates used for settlement calculations |

This historical rate acts as a fallback to ensure profit can still be calculated for outgoing members even when the annual distribution has not yet been declared.

### Summary of Profit Rate Selection

| Condition | Profit Rate Used |
|---|---|
| Declared profit distribution exists | Use the latest declared profit % from `FundProfitDist` |
| No declared distribution exists | Use historical profit rate from `FundRule` |

This approach ensures that outgoing members receive a fair profit allocation based on the most recent available profit rate.

---

# 9.6 Final Settlement Calculation

Final settlement is calculated in:

`calculatePfFinalSettlement()`

The system calculates:

- employee contribution entitlement
- employer contribution entitlement
- employee profit
- employer profit
- outstanding loan adjustment
- final payable amount

Results are stored in:

`FinalSettlementFund`.

---

# 9.7 Contribution Entitlement Rules

Contribution entitlement is determined by:

`FinalSettleEntitleRule`

Rules depend on:

- separation type
- membership duration
- fund policy

Example:

| Membership Length | Employee Contribution | Employer Contribution |
|---|---|---|
| Less than 1 year | 100% | 0% |
| One year or more | 100% | 100% |

---

# 9.8 Employer Contribution Forfeiture

Employer contribution may be forfeited if the member does not meet minimum membership duration.

Controlled by:

`MemWithdrawMinLenCompCon`

Condition:

membershipLength < requiredLength

Result:

Employer Contribution Entitlement = 0%

Employer contribution becomes forfeited.

---

# 9.9 Accounting for Forfeited Contributions

Forfeited contributions are posted to:

`FUND_EMPLOYER_CONT_FORFEITED`

### Accounting Entry

| Account | Debit | Credit |
|---|---|---|
| Employer Contribution Liability | amount | |
| Employer Contribution Forfeited | | amount |

---

# 9.10 Final Settlement Accounting Entries

Generated by:

`createJournalEntriesToPf()`

### Profit Allocation

Dr Retained Earnings  
Cr Profit Allocated – Employee  
Cr Profit Allocated – Employer  

### Contribution Settlement

Dr Employee Contribution  
Dr Employer Contribution  

Cr Member Settlement Payable  
Cr Employer Contribution Forfeited  

### Profit Settlement

Dr Profit Allocated – Employee  
Dr Profit Allocated – Employer  

Cr Member Settlement Payable  

### Loan Recovery

Dr Member Settlement Payable  
Cr Fund Loan Account  

---

# 9.11 Member Ledger Closure

Member PF balances are reversed using `MemberAcctDetail`.

| Transaction | Description |
|---|---|
| FUND_FINAL_SETTLE_EMPLOYEE | Reverse employee contribution |
| FUND_FINAL_SETTLE_EMPLOYER | Reverse employer contribution |

Final result:

**Member PF Balance = 0**

---

# 9.12 Final Settlement Amount

Settlement payable is calculated as:

Net Settlement Amount =

Employee Contribution  
+ Employer Contribution (if entitled)  
+ Employee Profit  
+ Employer Profit  
− Outstanding Loans  

Stored fields include:

- memberContAmt
- employerContAmt
- memberProfitAllocated
- employerProfitAllocated
- employerContForfeited
- totalLoanAmount
- netAmountPayable

---

# 9.13 Membership Closure

After settlement approval:

| Field | Value |
|---|---|
| MemberStatus | SEPARATED |
| MembershipTerminated | true |

PF loans are also closed.

---

## 9.14 Profit Distribution Process Flow

The profit distribution and final settlement process in the Provident Fund module follows the steps below.

### Step 1 — Member Contributions Posted
Employee and employer contributions are recorded in the member ledger during payroll processing. These transactions update the member contribution balances.

### Step 2 — Calculate Member Balances
The system retrieves the member’s opening balances and contribution transactions within the distribution period.

### Step 3 — Calculate Weighted Contribution Balances
Weighted balances are calculated to reflect the duration each contribution remained in the fund. This ensures fair profit allocation based on both amount and time.

### Step 4 — Determine Profit Distribution Rate
The system determines the profit rate by dividing the total distributable fund profit by the total weighted balances of all members.

Profit Rate = Total Profit ÷ Total Weighted Fund Balance

### Step 5 — Allocate Profit to Members
Profit is allocated to each member proportionally based on their weighted employee and employer balances.

Allocated profit is calculated separately for:

- Employee contribution
- Employer contribution

### Step 6 — Post Profit to Member Ledger
Allocated profit is recorded in the member ledger using dividend transaction types.

Typical transactions include:

- FUND_DIVIDEND_EMPLOYEE
- FUND_DIVIDEND_EMPLOYER

These transactions update the member's account balance.

### Step 7 — Check for Member Separation
If the member continues employment, the updated balances remain in the fund.

If the member is leaving the organization, the system proceeds with final settlement calculation.

### Step 8 — Calculate Final Settlement Profit
For outgoing members, profit is calculated up to the effective settlement date using the same weighted balance methodology.

### Step 9 — Apply Contribution Entitlement Rules
The system determines the member’s entitlement to employer contributions and profits based on predefined rules such as minimum membership period and separation type.

### Step 10 — Determine Employer Contribution Eligibility
If the member meets the eligibility criteria, employer contribution and employer profit are included in the final settlement.

If the member does not meet the eligibility criteria, the employer contribution becomes forfeited.

### Step 11 — Record Forfeited Employer Contribution
Any forfeited employer contribution is transferred to the employer forfeiture account instead of being paid to the member.

### Step 12 — Create Settlement Accounting Entries
Accounting entries are generated to record the final settlement payable and any forfeiture amounts.

### Step 13 — Recover Outstanding Fund Loans
If the member has any outstanding fund loans, the loan balance is deducted from the settlement amount.

### Step 14 — Reverse Member Ledger Balances
Member contribution balances are reversed in the member ledger to close the account.

### Step 15 — Close Membership
After settlement processing is completed:

- Member PF balance becomes zero
- Membership status is updated to separated
- Any remaining fund loan records are closed





## 9.15 Example Profit Distribution Calculation

The following example illustrates how profit is distributed to members based on their balances.

### Example Fund Balances

Assume the Provident Fund has three members with the following balances.

| Member | Employee Contribution | Employer Contribution | Total Balance |
|------|------|------|------|
| Member A | 10,000 | 10,000 | 20,000 |
| Member B | 15,000 | 15,000 | 30,000 |
| Member C | 25,000 | 25,000 | 50,000 |

Total fund balance:

20,000 + 30,000 + 50,000 = **100,000**

Total profit available for distribution:

**12,000**

---

### Step 1 — Determine Profit Rate

Profit Rate = Total Profit ÷ Total Fund Balance

Profit Rate = 12,000 ÷ 100,000

Profit Rate = **12%**

---

### Step 2 — Allocate Profit to Members

Each member receives profit proportional to their total balance.

| Member | Total Balance | Profit Rate | Profit Allocated |
|------|------|------|------|
| Member A | 20,000 | 12% | 2,400 |
| Member B | 30,000 | 12% | 3,600 |
| Member C | 50,000 | 12% | 6,000 |

---

### Step 3 — Split Profit Between Employee and Employer Portions

If employee and employer contributions are equal, the profit is divided equally between them.

Example for **Member A**:

| Profit Type | Amount |
|------|------|
| Employee Profit | 1,200 |
| Employer Profit | 1,200 |

These amounts are recorded in the member ledger as:

- FUND_DIVIDEND_EMPLOYEE
- FUND_DIVIDEND_EMPLOYER

---

### Step 4 — Update Member Account Balances

After profit distribution, the member balances become:

| Member | Previous Balance | Profit | New Balance |
|------|------|------|------|
| Member A | 20,000 | 2,400 | 22,400 |
| Member B | 30,000 | 3,600 | 33,600 |
| Member C | 50,000 | 6,000 | 56,000 |

These updated balances are stored in the member account tables and will be used in future profit distributions or final settlement calculations.



# 9.16 Example Profit Distribution Calculation

This example illustrates how profit is distributed to members and how final settlement is calculated.

---

## 9.16.1 Example Profit Distribution

Assume the fund has the following balances at the time of distribution.

| Member | Employee Balance | Employer Balance | Total Balance |
|------|------|------|------|
| A | 10,000 | 10,000 | 20,000 |
| B | 15,000 | 15,000 | 30,000 |
| C | 25,000 | 25,000 | 50,000 |

Total fund balance:

20,000 + 30,000 + 50,000 = **100,000**

Total profit available for distribution:

**12,000**

---

### Profit Rate

Profit Rate = Total Profit ÷ Total Fund Balance  

Profit Rate = 12,000 ÷ 100,000  

Profit Rate = **12%**

---

### Profit Allocation

| Member | Total Balance | Profit Rate | Profit Allocated |
|------|------|------|------|
| A | 20,000 | 12% | 2,400 |
| B | 30,000 | 12% | 3,600 |
| C | 50,000 | 12% | 6,000 |

If employee and employer balances are equal, the profit is split equally between employee and employer portions.

Example for **Member A**:

| Profit Type | Amount |
|------|------|
| Employee Profit | 1,200 |
| Employer Profit | 1,200 |

These values are recorded in the member ledger using the following transaction types:

- FUND_DIVIDEND_EMPLOYEE
- FUND_DIVIDEND_EMPLOYER

---

## 9.16.2 Example Final Settlement (No Forfeiture)

Assume **Member B leaves the organization** and is entitled to full contribution and profit.

| Component | Amount |
|------|------|
| Employee Contribution | 15,000 |
| Employer Contribution | 15,000 |
| Employee Profit | 1,800 |
| Employer Profit | 1,800 |
| Outstanding Loan | 2,000 |

Settlement calculation:

Net Settlement =  
Employee Contribution  
+ Employer Contribution  
+ Employee Profit  
+ Employer Profit  
− Outstanding Loan

Net Settlement =  

15,000  
+ 15,000  
+ 1,800  
+ 1,800  
− 2,000  

**Final Settlement Payable = 31,600**

---

## 9.16.3 Example Final Settlement with Employer Contribution Forfeiture

Assume a member leaves before completing the required membership period.

| Component | Amount |
|------|------|
| Employee Contribution | 12,000 |
| Employer Contribution | 12,000 |
| Employee Profit | 1,200 |
| Employer Profit | 1,200 |
| Outstanding Loan | 1,000 |
| Employer Contribution Entitled | 0 |

Because the member is not entitled to employer contribution:

Employer Contribution Forfeited = **12,000**

Settlement calculation:

Net Settlement =  

Employee Contribution  
+ Employee Profit  
+ Employer Profit  
− Outstanding Loan

Net Settlement =  

12,000  
+ 1,200  
+ 1,200  
− 1,000  

**Final Settlement Payable = 13,400**

The forfeited employer contribution is transferred to the **Employer Contribution Forfeited account** instead of being paid to the member.

---

After settlement approval:

- Member PF ledger balance becomes **0**
- Membership status becomes **SEPARATED**
- Loan balances are closed


9.17 Profit distribution transaction
The Provident fund generally distributes profit earned during the year to the members. 

The profit distribution process is simple and straight-forward. 
1) Create a new Profit distribution and update the % of profit to be distributed.
2) From the list screen (as below), run the calculation which will calculate distribution of profit for individual members.

### 9.17.1 Create Profit dist

Just update the profit distribution %:

<img width="1262" alt="image" src="https://github.com/user-attachments/assets/17728eb5-4afa-44ca-87ee-2412c1677cf0" />

Then from list screen calculate:

<img width="1262" alt="image" src="https://github.com/user-attachments/assets/ed1360a7-faa1-437c-a9b0-fb8204e65264" />


### 9.17.2 Display members profit distribution

Path: Provident fund > Membership > Fund profit dist mem

Select the profit Distribution, members list of profit distribution will be displayed automatically.

<img width="1261" alt="image" src="https://github.com/user-attachments/assets/1808fbca-699a-4a9d-ad7e-6d44a50cfec8" />


# 10.0 Bank-cash transactions

Bank or cash transactions can be processed to deal with - 

1 - General - payment of expenses and receipt of misc. revenues
2 - Loan payments
3 - Early loan repayments
4 - A/P - Withdrawal of membership 
5 - Final settlements

### 10.1.1 General - payment of expenses and receipt of misc. revenues

### 10.1.4 A/P - Withdrawal of membership



## 10.2 General ledger
When Bank cash entries are posted, general ledger details and Trust gl account balance is updated e.g. a Fund loan of 60,000 paid reflected as follows in the Trust GL account details:

<img width="1766" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/db4d524e-5b32-440d-81cf-930699010e1f">


### 10.3 Journals
Journals can be created manually for accounting closing apart from payroll interface journals.




## 11.0 Financial statement

### 11.1 Income/expense and Profit distribution

Menu path: Accounts > Financial Statement > tab: Profit & Loss

<img width="1267" alt="image" src="https://github.com/user-attachments/assets/dbc68d2f-eaf8-40dc-aec0-64495e393f1a" />


# 20 Master data
## 20.1 Chart of account
### 20.1.1 GL Account

#### Create Account group
Menu: Master data > Accounts > Accounts Group

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/8319697b-7564-4a48-bdc3-d17b23e5deaa" />

#### Create GL Account
Menu: Master data > Accounts > Accounts

<img width="1276" alt="image" src="https://github.com/user-attachments/assets/7b61bcbb-c69b-4f3f-9df6-119108ca92de" />

### 20.1.2 Chart of account

Create chart of account of the fund

Menu: Provident fund > Accounts > Chart of account

<img width="1089" alt="image" src="https://github.com/user-attachments/assets/c0d73874-87f0-4aa9-84c8-01262910bcf0" />

Create Chart of account
After you have created list of Accounts (GL Accounts), you can build the chart of account for the Provident fund by selecting the related Accounts and add.

<img width="1037" height="706" alt="image" src="https://github.com/user-attachments/assets/453a59b6-95b9-499d-9adb-dc8c822ccad9" />


## 20.2 Control account
Menu: Master data > Accounts > Control account

<img width="1083" alt="image" src="https://github.com/user-attachments/assets/e52880d1-9198-4cad-bdd1-c6606cb4416e" />

Create the control account for each fund before starting transactions without which the interface journals will not be processed.

Note that, in order to have it functioning, you have to also maintain related control accounts in Payroll module - 

a) [Control account](https://github.com/inteacc/hrishelp/wiki/Payroll-management#262-control-account) 
b) [Control account PR](https://github.com/inteacc/hrishelp/wiki/Payroll-management#263-control-account-pr)

## 20.3 Investment type
As there are several categories of investments, the investment type is built with different attributes related to income type, terms etc. 


