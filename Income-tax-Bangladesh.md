# 1.0 PAYROLL TAX RULE

Tax rule is maintained by the Taxpayer category.

Here is an example of the tax rule for a category.

<img width="1366" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/b7f524dd-faa6-4353-a08c-ce693ac61794">

Different rules are explained below:

## 1.1 Taxpayer category
* Male
* Female
* 65 years old
* Disabled
* Gender diversified
* Freedom fighter

<img width="1111" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/69d59e4a-5266-4b9b-b39e-7da18ea3a697">

### Tax residency
The options are Bangladeshi resident, Bangladeshi non-resident, Foreigner resident and Foreigner non-resident

## 1.2 Income year
The income year and assessment year are defined and linked

### Min tax applicable
Check this option if the minimum tax is applicable for the category. However, if the minimum tax varies from region or region then 

### Min tax by region

<img width="1090" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/7409577c-19e4-4786-9a63-e21ed118d124">

User-definable tax region and company's operating location mapped with the minimum tax. Employees are mapped to minimum tax through respective operating locations.

## 1.3 Disable dependent allowance
Check this option if there is any deductible allowed from total income during the assessment year. When checked, a field will appear to enter the amount. Disable dependent allowance is deducted from the total income to calculate the taxable income.

## 1.4 Income exemption rule

<img width="1364" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/7cdaac53-62e9-4e43-9252-1d5feffe73c8">

### Income exempt
Check this option if the rule for income exemption from income tax is applicable.

### Exempt type

Option: "Portion of total income and max amount smaller"
The rule works as follows: The total income of the assessee is divided by the "Income portion devisor" value you enter but the max amount would be from "Max exempt amt"

## 1.5 Tax rate table
Table to define respective 0 (zero) tax slab and incremental taxable income with the respective rate of tax.

## 1.6 Investment tax credit/rebate rule

<img width="1294" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/03d7afc1-7a99-45b8-90ec-31e5a4320f47">

Check if the Investment tax credit/rebate is applicable when this rule is used in any tax rules

Calculation:
Whichever is lower from the following three
1) "Total income" x "Invest max percent on inc" / 100 x "Tax credit percent"
2) "Total income" x "Income percent as base" / 100
3) "Max rebate amount"

As per the income year 2023-24/assessment year 2024-25 the calculation is as follows:
1) 20% of total income x 15% (actual investment in recognized category of investment which is max 20% of income).
2) 3% of total income
3) Max rebate amount of BDT10,00,000

whichever above is lower to be deducted from the calculated tax but the tax amount will not go below the respective employee's minimum tax applicable. 

### Last month calc invest base
Use this option to select the following two options:
1) Investment is considered in full with the assumption that the respective employees are investing in full without capturing employee-wise details of investments
2) Actual investment - in this case, every employee's actual investment has to be updated. During the last month's tax calculation, the tax engine will take only the extent of actual investment by respective employees (not exceeding the max amount). Accordingly, the investment tax credit amount will be adjusted if applicable. 


# 2.0 INCOME AND TAXABLE INCOME CALCULATION



# 3.0 TAX CALCULATION


# 4.0 TAX DEDUCTION FROM PAYROLL (TDS)


# 5.0 TREASURY CHALLAN


# 6.0 TAX CERTIFICATE AND REPORTS

