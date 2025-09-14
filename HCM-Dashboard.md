This document describes the KPIs in the dashboard of Inteacc Human Capital Management system.

<img width="1305" alt="image" src="https://github.com/user-attachments/assets/9bf9d32b-e0dc-4fd9-85fa-7c3836e0215b" />

The definition, formula, description of each KPIs are as follows:
 
# 1. Workforce Composition & Demographics

## 1.1 Total Employees and Trend
**Definition:** Count of total number of employees at the end of the month. The trend is calculated monthly with the same formula.

**Formula:**
$$TotalEmployees = \text{Count}(\text{ActiveEmployees at End of Period})$$

**Where:**
- **ActiveEmployees** = employees with active employment status (permanent, contract, probation, part-time).

**Example:**
If at the end of January there are 120 employees and at the end of February 125 employees, the headcount trend shows a +5 increase.



## 1.2 Gender Distribution
**Definition:** Measures the ratio of employees by gender.

**Formula:**
$$GenderRatio = \frac{\text{EmployeesOfGender}}{\text{TotalEmployees}} \times 100$$

**Where:**
- **EmployeesOfGender** = number of employees in a given gender category.
- **TotalEmployees** = total active employees.

**Example:**
If 60 are male, 40 are female, and 20 are others, out of 120 employees: Male = 50%, Female = 33.3%, Others = 16.7%.



## 1.3 Age Distribution
**Definition:** Workforce aging analysis, grouped by age brackets.

**Formula:**
$$AgeDistribution = \frac{\text{Count}(\text{Employees in AgeGroup})}{\text{TotalEmployees}} \times 100$$

**Where:**
- **AgeGroup** = predefined age categories (e.g., <25, 25–34, 35–44, 45–54, 55+).

**Example:**
If 30 employees are in the 25–34 range out of 120 total, then distribution is 25%.

---

# 2. Recruitment & Onboarding

#### 2.1 New Hires
**Definition:** Number of employees onboarded in a given period.

**Formula:**
$$NewHires = \text{Count}(\text{Employees with JoinDate in Period})$$

**Where:**
- **JoinDate** = the official employment start date.

**Example:**
If 5 employees joined in January, New Hires = 5.



## 2.2 Time to Fill
**Definition:** Average number of days taken to fill open positions.

**Formula:**
$$TimeToFill = \frac{\sum (\text{FilledDate} - \text{RequisitionOpenDate})}{\text{NumberOfFilledPositions}}$$

**Where:**
- **FilledDate** = date when position was filled.
- **RequisitionOpenDate** = date when hiring request was opened.

**Example:**
If 3 positions took 20, 30, and 25 days, then Time to Fill = (20+30+25)/3 = 25 days.

---

# 3. Retention & Attrition

## 3.1 Attrition Rate
**Definition:** Percentage of employees leaving the company in a given period.

**Formula:**
$$AttritionRate = \frac{\text{EmployeesWhoLeft}}{\text{AverageEmployees}} \times 100$$

**Where:**
- **EmployeesWhoLeft** = number of employees who left during the period.
- **AverageEmployees** = (Employees at Start + Employees at End) / 2

**Example:**
If 20 left, start was 100 and end was 80: Average = 90, Attrition Rate = (20/90) × 100 = 22.22%.



## 3.2 Average Tenure
**Definition:** Measures how long employees stay with the company.

**Formula:**
$$AverageTenure = \frac{\text{TotalYearsOfService}}{\text{TotalEmployees}}$$

**Where:**
- **TotalYearsOfService** = sum of years worked by all employees.

**Example:**
If total years = 18 across 5 employees, tenure = 18/5 = 3.6 years.

---

# 4. Attendance & Productivity

## 4.1 Absenteeism Rate
**Definition:** Percentage of workdays lost due to absence.

**Formula:**
$$AbsenteeismRate = \frac{\text{AbsentDays}}{\text{TotalWorkdays}} \times 100$$

**Where:**
- **AbsentDays** = number of non-approved absent days.
- **TotalWorkdays** = employees × scheduled workdays.

**Example:**
100 employees × 22 days = 2200 workdays. If 200 absent, Absenteeism = 200/2200 × 100 = 9.09%.


## 4.2 Overtime Hours
**Definition:** Tracks total overtime worked by employees.

**Formula:**
$$OvertimeHours = \sum (\text{All Overtime Hours in Period})$$

**Where:**
- **Overtime Hours** = hours beyond contracted schedule.

**Example:**
If employees logged 150 hours in January, Overtime Hours = 150.

---

# 5. Payroll & Compensation

## 5.1 Payroll Accuracy
**Definition:** Percentage of payroll runs completed without errors.

**Formula:**
$$PayrollAccuracy = \frac{\text{ErrorFreeRuns}}{\text{TotalRuns}} \times 100$$

**Where:**
- **ErrorFreeRuns** = payrolls without errors.
- **TotalRuns** = all payroll cycles executed.

**Example:**
If 11 of 12 runs were error-free, Accuracy = 91.67%.



## 5.2 Average Salary per Employee
**Definition:** Measures average pay per employee.

**Formula:**
$$AverageSalary = \frac{\text{TotalSalary}}{\text{EmployeeCount}}$$

**Where:**
- **TotalSalary** = sum of salaries paid in period.
- **EmployeeCount** = number of employees paid.

**Example:**
If salaries = $500,000 across 100 employees, average = $5000.



## 5.3 Overtime Cost Trend
**Definition:** Tracks overtime costs as a percentage of payroll.

**Formula:**
$$OvertimeCost\% = \frac{\text{TotalOvertimeCost}}{\text{TotalPayroll}} \times 100$$

**Where:**
- **TotalOvertimeCost** = overtime hours × rate.
- **TotalPayroll** = gross salary + benefits + overtime + allowances.

**Example:**
If overtime = $12,000 and payroll = $500,000, Overtime % = 2.4%.

---

# 6. Learning & Development

## 6.1 Training Hours per Employee
**Definition:** Average hours of training provided per employee.

**Formula:**
$$TrainingHours = \frac{\text{TotalTrainingHours}}{\text{EmployeeCount}}$$

**Where:**
- **TotalTrainingHours** = sum of training hours.
- **EmployeeCount** = employees who received training.

**Example:**
If 200 hours delivered to 50 employees, average = 4 hours per employee.

---

# 7. Engagement & Satisfaction

## 7.1 Employee Engagement Score
**Definition:** Average survey score on engagement.

**Formula:**
$$EngagementScore = \frac{\sum (\text{SurveyScores})}{\text{NumberOfResponses}}$$

**Where:**
- **SurveyScores** = engagement responses per employee.

**Example:**
If survey responses sum to 320 over 100 employees, score = 3.2/5.



## 7.2 eNPS
**Definition:** Measures likelihood of recommending a workplace.

**Formula:**
$$eNPS = \text{%Promoters} - \text{%Detractors}$$

**Where:**
- **Promoters** = % scoring 9–10.
- **Detractors** = % scoring 0–6.
- **Passives** = % scoring 7–8 (ignored).

**Example:**
If 50% promoters, 20% detractors: eNPS = 30.

---

# 8. Compliance & Diversity

## 8.1 Compliance Training Completion
**Definition:** Percentage of employees completing compliance training.

**Formula:**
$$ComplianceRate = \frac{\text{Completed}}{\text{Assigned}} \times 100$$

**Where:**
- **Completed** = employees who finished training.
- **Assigned** = employees required to take training.

**Example:**
If 90 out of 100 completed, rate = 90%.



## 8.2 Diversity Ratio
**Definition:** Representation of diverse groups.

**Formula:**
$$Diversity\% = \frac{\text{DiverseEmployees}}{\text{TotalEmployees}} \times 100$$

**Where:**
- **DiverseEmployees** = employees in target diversity groups.

**Example:**
If 30 out of 120 employees are women, ratio = 25%.

---

# 9. Loan to Employees

## 9.1 Loan Utilization Rate
**Definition:** Percentage of employees availing loans.

**Formula:**
$$LoanUtilization = \frac{\text{EmployeesWithLoan}}{\text{TotalEmployees}} \times 100$$

**Where:**
- **EmployeesWithLoan** = employees with active loans.

**Example:**
If 40 of 200 employees have loans, utilization = 20%.



## 9.2 Loan Repayment Default Rate
**Definition:** Measures percentage of employees defaulting on repayment.

**Formula:**
$$DefaultRate = \frac{\text{EmployeesDefaulted}}{\text{EmployeesWithLoan}} \times 100$$

**Where:**
- **EmployeesDefaulted** = employees missing repayments.

**Example:**
If 5 of 40 employees defaulted, default rate = 12.5%.