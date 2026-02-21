
# 1.0 Pay scale structure and initial salary

<img width="1088" alt="image" src="https://github.com/user-attachments/assets/0f3eda25-2fba-433c-9034-15534c809fb4" />


## 1.1 Allowances

## 1.2 Pay scale structure
The [Pay Scale Structure](https://github.com/inteacc/hrishelp/wiki/Payroll-management#230-payscale-structure) is defined in payroll module. 

## 1.3 Pay scale structure mapping with employee profile
You can defined How the Salary Pay Scale structure will be available to select in Employee profile for selection. In a complex environment, the Salary Pay Scale structure can be mapped with multiple key fields with combination of Functional area, Employee Category, Operating Location and Employee Job Grade:

https://github.com/inteacc/hrishelp/wiki/Payroll-management#232-pay-scale-structure-map

## 1.4 Employee Category - Pay Scale map
In Payroll rule, there are two different ways how you can setup employees pay-scale structure described in [pay-scale structure mapped](https://github.com/inteacc/hrishelp/wiki/Payroll-management#232-pay-scale-structure-map).


<img width="1259" alt="image" src="https://github.com/user-attachments/assets/64c1ae11-fe11-4b81-8dd4-cbf39268a048" />

You can select one or multiple keys lines to apply the Pay scale structure together. 


# 2.0 Initial salary of the employee
The initial salary of any new employee is updated directly when the employee profile is created (tab: Salary).

<img width="1794" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/ae17498e-955a-41e9-9fe7-0a82c400f964">

Description, option, and usage of the fields:

| Field                    | Description and usage                                                                                     |
|--------------------------|-----------------------------------------------------------------------------------------------------------|
| Pay type                 | The options are - <br/> - Pay scale <br/> - Consolidated monthly <br/>                                    |
| Pr pmt method            | The payroll payment method is user-defined. For example, direct bank transfer, payment in cash, etc.       |
| Pr pmt method second.    | Secondary payment method, if required. The options are the same as to "Pr pmt method" above.                 |
| Pay overtime             | If this option is checked, the payroll system will automatically calculate overtime allowances of the employee based on hours of overtime worked and the configuration of overtime calculation rules defined. When you create a new employee, this field is automatically inherited from the [employee category](https://github.com/inteacc/hrishelp/wiki/Organization-and-compensation-management/_edit#employee-category) selected. However, you can turn it on or off anytime as appropriate.                                  |
| 

### Employee salary approval
In order to put the employee's salary on approval check the field "ready for approval" in the Salary tab of the Employee profile. Once the salary is approved, the active employee will be included in the payroll processing automatically.


## 2.2 Annual Salary review
Annual salary review is generally done once a year based on the performance rating of the employees which is the result of employee performance appraisal. 

### Salary review event
As the first step of the salary review, the salary review event should be created that specifies the salary increment budget and % of rewards against different performance ratings.


### Salary review and calibration
When the performance management module is used within Inteacc HCM systems, the performance rating is automatically imported into the annual salary review system. However, in the absence of a performance rating or if the performance module is not used, the managers have the option to update the performance ratings of the employees with his/her scope within the annual review screen.

There are two simple steps to complete the process:
- Manager 

### Salary increase effective from past date
If the salary increase effective date is in the past for which the salary is already processed, there will be a salary increment document created automatically that you can see from "Payroll > Salary incr arrears" menu. The absolute amount will be also calculated when salary is processed.

This arrear calculation will include also the employee/employer's contribution to the funds (provident fund, gratuity fund etc.)

## 2.3 Salary review and promotion - ad-hoc
Salary review and promotion can also be done beyond the annual salary review on ad-hoc basis. Just use the menu option for Salary Incr/promotion.

## 2.4 Posing salary incr/promotion
Salary reviews and promotions should always be posted after the effective date. Ideally, the effective date is on or before the next payroll start date. 

Example 1: 
The effective date is 1st July and the payroll dates are from 1st Jul to 31 Jul then this incr/promotion can be posted anytime after the salary June is processed and ready for payment.

Example 2:
The effective date is 16th July and the payroll dates are from 1st Jul to 31 Jul then this incr/promotion can be posted anytime after the salary July is processed and ready for payment.

If the effective date is in the past for which the salary payment is already processed/ready for paymemt then the arrear salary will be calculated automatically as explained [in payroll module](https://github.com/inteacc/hrishelp/wiki/Payroll-management#arrear-salary-calculation) 


## 2.5 Perquisite
Non-cash benefit given to employee in the form of perquisite e.g. Company provided car.

<img width="192" alt="image" src="https://github.com/user-attachments/assets/7691a8ff-1ee9-4e85-a5a0-c4eb9596fb1a" />


### 2.5.1 Perquisite Master data
Menu path: Master data > Perquisite

<img width="1261" alt="image" src="https://github.com/user-attachments/assets/cea06118-c76c-4a84-8114-954807f591cf" />


### 2.5.2 Perquisite to Employee
When any perquisite is given to any employee, record it here:

Path: Compensation management > Employee Perquisite

<img width="1262" alt="image" src="https://github.com/user-attachments/assets/8e3b1a89-6a1c-48bd-9958-1e36828f8ea4" />


### 2.5.3 Perquisite approval

Checker/Maker option to create and approve perquisite to specific employees

<img width="1264" alt="image" src="https://github.com/user-attachments/assets/85f51296-9285-4310-8bec-35e4914d4791" />



# 3.0 Cost of Living Adjustment (COLA)

COLA process overview

<img width="1257" alt="image" src="https://github.com/user-attachments/assets/6df07884-620c-4ad8-9450-a1f172225fa9" />


## 3.1 Create COLA
Create Cost of Living Adjustment entry in the screen below in order to adjust employees salary across the organization as per the increment amount of percentage defined in this transaction and approved accordingly.

### 3.1.1 Create the entry with basic data and save:

<img width="1144" alt="image" src="https://github.com/user-attachments/assets/a6b6d076-72a5-4b0c-9d91-11f51bbb7068" />



Select the COLA profile from the list screen above that you have created and Click on "Load all Payscale Structures" button to have the COLA profile tables loaded with the Slab/Fixed Salary Paysacle structure as well as Salary band based payscale structures.

Once loaded, edit the COLA with increase % of amount for each Payscale structures as applicable.


### 3.1.2 Update details and salary

<img width="1265" alt="image" src="https://github.com/user-attachments/assets/6e4d04ed-6c76-4577-85b9-1e9065f3e410" />

Note that, this is not a performance reward rather applies to all employees based on the employee grade/salary pay scale structure selected.

### 3.1.3 COLA Exception
The individual employee's COLA entitlement is maintained as per the terms of the service in maintained in employee profile.

<img width="1437" alt="image" src="https://github.com/user-attachments/assets/852c9c22-ec2f-410c-9ce3-832c627ba8ac" />



## 3.2 Approve COLA
Inteacc Standard approval workflow is used to define approval authorities and manage the approval process.

Once the COLA is approved, it is not available to edit anymore.

## 3.3 Check and Post COLA
If the Workflow is not implemented, the alternative is to use "Check and post" option. After the COLA is checked and approved it is ready for posting. 

When Posted, the Compensation Management Engine automatically updates the following data:

Menu path: Organization > Employee profile
<img width="1316" alt="image" src="https://github.com/user-attachments/assets/99aff3d8-a89d-4935-89cf-f0ac264cf725" />


### 3.3.1 Update Salary and/or salary band in the Pay scale structure
Update Gross Salary and breakdown of the new gross salary into different components. This is visible in Employee Profile (Salary tab).


### 3.3.2 Salary Increment transaction

Creates Salary increment transaction for each employee with reference to increment type e.g. COLA.

Menu path: Compensation mgt > Salary Inc.

<img width="1141" alt="image" src="https://github.com/user-attachments/assets/5646cdaa-6111-4262-bcf4-7b42ccee204a" />

Once the compensation management team checks and confirms posting, the system then updates the individual employee's salary.


### 3.3.3 Employee salary update

Menu path: Organization > Employee profile: Salary tab

Update employee's individual salary based on the COLA adjustment posted


### 3.3.4 Arrears from COLA
If the effective date of COLA is in the past for which the salary is already processed for the period, the system will automatically initiate arrears salary for each employee.

Menu Path: Payroll > Salary incr Arrears

<img width="1148" alt="image" src="https://github.com/user-attachments/assets/c423299f-5ecc-46cc-a3c4-4f8adfa2ced3" />


 

