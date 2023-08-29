# LOAN MANAGEMENT
## Loan type
Loan type is user-definable including different attributes of the loan e.g. charging interest.

Each loan may optionally have criteria for entitlements which is also user-definable.

<img width="422" alt="image" src="https://github.com/inteacc/erphelp/assets/96451852/9efd4219-3190-46b8-b7d8-64b31409ce36">

## Loan profile
Company policy to define loan profiles that include attributes of loan like interest bearing or not, rate of interest, if there is any criteria to be fulfilled to get the loan, etc.


## Loan application
The loan applications can be created and submitted by the employee online or by the HR team for the employees.

### Loan application by employee
When the loan application is created by the employee, the application will have approval status 'Draft' (i.e. Process State = Draft). When the employee submits for approval, a workflow is triggered. The loan application moves on to the next steps only after approval.


### Loan application by HR
The loan application can also be created for an employee by an HR person. In this case, no approval workflow will be necessary. HR person will approve automatically.

## Loan Payment
Once the loan application is approved, it will be available in Bank-Cash transaction for payment in the fund management module (i.e. Provident fund, gratuity fund etc).
 
On the contrary, there is no payment transaction for Payroll loans unless it is integrated with the accounting module.


## Loan Acct
In case it is related to a payroll loan, and If it is not integrated with the accounting module, instead of payment through the Bank transaction, the payment info is to be updated in the loan account manually. Before the payment info is updated, a loan account needs to be created too. On the other hand, in case the loan is related to the fund module, when the payment is made (and posted) then the Loan account will be created as well and this payment info is updated automatically.

## Loan installment deductions
Loan installments are automatically deducted from the payroll module. The deduction is based on the deduction date of the installment schedule of the respective loan account.

## Reschedule installments
Change the deduct date from the rescheduled menu.
There are two different scenarios that can be managed in rescheduling i.e. 
* Change the date of any specific installment as a one-off rescheduling, e.g. move one month's installment to another month for deduction.
* Change the total remaining number of installments. 



## Early settlement
Here is the step-by-step process for early settlement:

### For Payroll advances or company loans
1. Early settlement application
1. Approval
1. Early settlement amount receipt (manual update)

When the early settlement application is updated with the received amount (If the payroll is integrated with Accounting systems, this is automated  like the fund accounting process below)
 
### For Funds loans early settlement
1. Early settlement application
1. Approval
1. Bank-cash transactions to receive from members

The Bank-cash transaction is processed by the accounting department and automatically updates the following:
* Early settlement app
* Loan account and installment payment schedule
 
If there is any early settlement application is processed during the payroll processing cycle, the following rules are applied:


