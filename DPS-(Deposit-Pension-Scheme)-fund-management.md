# DPS Process Overview


<img width="1428" alt="image" src="https://github.com/user-attachments/assets/ad80a9e3-dbee-4504-ac41-ffda6db8dded" />


# 1.0 DPS account application
Employees can submit application through self-service menu only themselves or through DPS admin user.

<img width="1225" alt="image" src="https://github.com/user-attachments/assets/e2330caa-a3c1-4c79-bcaf-2fe318ad0522" />


## 1.1 Self-service
When applying through self-service, the automatic selected employee name will be the user's own name.
Update related fields e.g. DPS fund, scheme, monthly deposit, nominee(s) etc.
 
<img width="2022" alt="image" src="https://github.com/user-attachments/assets/4882ce17-93ef-46d9-9f2a-4d777be7ca92">

In case of self-service, when you submit, approval workflow will be initiated for approval.

## 1.2 Application by DPS admin user
Same process above, in this case, the admin user will have option to select employee. Upload manual application, if applicable, in PDF.
In case of application submitted by the admin user, the presumption is that it is a manual application which has been approved already, therefore, it will have approved status automatically.



# 2.0 DPS Account
The next step is, the employee deposit's the first month's amount direct into respective fund's bank account or cash to accounts who then creates the entry and DPS account is opened accordingly.

<img width="2034" alt="image" src="https://github.com/user-attachments/assets/dae11401-f33f-4a7d-b544-77facad3dddc">

The nominee in the DPS application will automatically loaded into the DPS account. Account statement i.e. monthly payment schedule will also be scheduled automatically.

# 3.0 Instalment payment
Generally, the monthly installments are deducted from salary automatically every month. However, sometimes, employees may need to deposit outside the payroll process e.g. long leave without pay. In such events, the accounts team will receive the payment.

<img width="966" alt="image" src="https://github.com/user-attachments/assets/e375f3e8-8ac1-46e2-8eca-edcd92bbfc60" />

This can be advance payment or payment with a fees defined in the configuration.

## 3.1 Instalment payment transaction:

<img width="2022" alt="image" src="https://github.com/user-attachments/assets/c9d6c4b7-993b-42f0-98c8-596ee1476caa">

## 3.2 Penalty collection due to delay 
The Installment payment outside the payroll process described above will automatically deduct the late payment penalty, if applicable.

# 4.0 DPS Unpaid, on-hold and cancellation

There is an option in the system to show the list of DPS of which instalments are unpaid more than the months defined (max missed payment) in the DPS fund profile:

<img width="1791" alt="image" src="https://github.com/user-attachments/assets/30f42882-c566-4ab9-aa94-b9437862a13a" />

The max missed payment is calculated from number of installments falling under any date before the current date and unpaid.

This option provides -
* Visibility of the DPS accounts where the monthly installments are unpaid (> max missed payments), if any
* Option to put on hold the DPS account for cancellation process, or revert it even.

<img width="2048" alt="image" src="https://github.com/user-attachments/assets/ba133dbc-072f-424b-b9fb-54d857763c5f">


## 4.1 Hold DPS
Any DPS having number of installments unpaid > max missed payments, can be put on hold for installment deductions by the DPS admin user.

<img width="1658" alt="image" src="https://github.com/user-attachments/assets/bf1547ae-7e30-42eb-97bb-7250d69aa8bb" />


## 4.2 Unhold DPS
Any on-hold DPS can be unhold by the DPS admin user.

<img width="1659" alt="image" src="https://github.com/user-attachments/assets/d3b05d28-03c3-42a0-8a60-7821617e09ca" />


## 4.3 Cancellation
After the DPS account is put on hold, you will have option to cancel as appropriate. Select the radio button "on-hold" to display all the on-hold DPS accounts, select the DPS account when the "Cancel" button will be activated as shown in the screen-shot below. 

<img width="1659" alt="image" src="https://github.com/user-attachments/assets/7939f956-f544-44e6-b0d5-4957ec3a867e" />



When DPS is cancelled, a cancellation document will be created automatically as below:

<img width="1795" alt="image" src="https://github.com/user-attachments/assets/f60870fc-8aa0-4a4e-8c28-d1419db6e5f2">

this will be available for final settlement/refund.

# 5.0 Final settlement

## 5.1 Final settlement document

A DPS final settlement can be originated from different routes that you can select from the drop-down menu in the final settlement screen.

<img width="1265" alt="image" src="https://github.com/user-attachments/assets/6b12844f-eb8f-4d67-93a2-df2f0b9b8713" />

Click calculation button to refresh the final settlement calculation automatically.

Final settlement is created either of the following routes:
1. On Maturity
1. On Cancellation
1. On Early settlement application

<img width="355" alt="image" src="https://github.com/user-attachments/assets/dc599c9c-c21e-4ace-8377-eb79a8bdfa21">

Depending on the route of the final settlement and age of the DPS account, the final settlement will be calculated automatically following the roles defined.

## 5.2 Cron Job for Final settlement on maturity
Create a cron job for the class: "createDpsFinalSettlementJob" in order to automatically create final settlement when any DPS is matured.


## 5.2 Payment
While the payment of DPS account remains the functionality of accounting system, there is an option to update the payment information of the final settlement of the DPS account.

<img width="1767" alt="image" src="https://github.com/user-attachments/assets/a46ad3d9-1e84-4c7e-b847-ecc78078e2cf">

In case of separation, the final settlement document is created automatically when the separation case is approved in the system.

This final settlement amount will be the payable to the employee which is settled by accounts and update is made accordingly.

# 6.0 Interest provision

From interest provision screen, click on the calculate button, this will calculate the interest provision automatically for all the individual DPS accounts.

<img width="2021" alt="image" src="https://github.com/user-attachments/assets/6dfa726c-b455-4145-95bd-cfc444480593">

# 10.0 Configuration and master data

## 10.1 Fund rule

Menu: Master data > Employee fund > Fund rules

<img width="1450" alt="image" src="https://github.com/user-attachments/assets/0ecae9ed-afcb-4f4d-9305-4f71ce27fc9d" />


## Fund rule field details
- **Employee fund profile**: DPS DPS Fund
- **Rounding rule**: No rounding
- **Max DPS acct no**: 5
- **Allowance final settle**: (Linked allowance)
- **Allowance prov**: 5656 DPS Provision
- **Apply retire date criteria**: ✅
- **Retirement age**: 60
- **DPS installment criteria**: DPS contribution and loan inst max 50% of gross salary

---

## Fund Final Settlement Rule Table

| Separation Type | Job Len Month From | Job Len Month Less Than | End of Term Benefit Except | Profit Percent | Description |
|------------------|--------------------|--------------------------|----------------------------|----------------|-------------|
| Retirement       | 0                  | 12                       | False                      | 0              |             |
| Retirement       | 12                 | 60                       | False                      | 7              |             |
| Retirement       | 60                 | 120                      | False                      | 9              |             |
| Redundancy       | 0                  | 12                       | False                      | 0              |             |
| Redundancy       | 12                 | 60                       | False                      | 7              |             |
| Redundancy       | 60                 | 120                      | True                       | 7              |             |
| Resignation      | 0                  | 12                       | False                      | 0              |             |
| Resignation      | 12                 | 60                       | False                      | 7              |             |
| Termination      | 0                  | 12                       | False                      | 0              |             |
| Termination      | 60                 | 120                      | False                      | 9              |             |



## 10.2 Eligibility

Menu path: DPS Fund > DPS Schemes

You may select the Employee category criteria for the employees to be qualified for an application. 

<img width="1443" alt="image" src="https://github.com/user-attachments/assets/02f5881a-91bf-4607-9d0e-67ee9a08b284" />


## 10.3 Scheme and maturity amounts

Define different monthly instalment amounts, years of terms and the final payment amount.

<img width="1452" alt="image" src="https://github.com/user-attachments/assets/4abc3a1a-2f38-48b4-968c-e28ede00ff3a" />


## 10.4 DPS Early close rules

Predefined interest rate for different ages of DPS account for calculation of interest.

<img width="1448" alt="image" src="https://github.com/user-attachments/assets/c094e9d8-b5e8-478f-a3e0-75baf2e24089" />


