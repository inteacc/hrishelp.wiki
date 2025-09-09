In Inteacc, you can design/define the workflow for different documents/transactions.

Here is a few simple steps for the workflow from creation to approval!

# 1 WORKFLOW DESIGN
Menu path: Master data > Workflow > Workflow > Create

<img width="1308" alt="image" src="https://github.com/user-attachments/assets/cd7cda97-8d8c-44a7-92d7-52f3fc542579" />



## 1.1 Select workflow fields
- WF category: The workflow category is the related transaction for which we are creating the workflow. You will find it in the combo box.
- Entity name: Related table name
- Description - optional
- Use delegation of authority (DOA): When checked, this will activate the management of days/amount each approver can approve.
- Limit amount field - This field is mandatory when you check the "use delegation of authority". You will find one or more fields (numeric field) in the combo box to select from. The field you select, this option will be used by the application dynamically to apply the delegation of authority defined in the workflow approval steps.
- Notify employee by email: When selected, the applicant employees will receive email notifications when there is a changes in submitted application for approval e.g. when approved, when declined, when returned for correction etc. Make sure you maintained the respective Message Templates before activating the option.
- List of approval steps and approvers with rules as defined below:


## 1.2 Approver group
This option is used when there is more than one user who can approve. The required number of approvers can also be defined. Typically, this can be assigned to a committee where for example any 2 out of 5 approvers may complete the approval.

<img width="1766" alt="image" src="https://github.com/user-attachments/assets/1d0fb4c4-cd10-4f07-97ce-4c3ab3b2bd16">

## 1.3 Job grade as approver
When job grades are selected as an approver, the approver user is selected dynamically based on the nearest higher manager or manager's manager or the above until the manager is holding the grade designated for approval.

When the employee for which the approval is required holds the same grade or even higher, the system automatically selects the manager of the employee to be the next level approver.

<img width="1759" alt="image" src="https://github.com/user-attachments/assets/8aedf774-6691-4a0d-8917-b120e305b454">

When the employee himself holds the same level of an approver or higher, the user is selected based on the grade-level field (as marked above) which is senior to the employee.

## 1.4 Operating Location Authority as approver

The Operating locations are defined by hierarcy of Operating locations having parent Operating location defined as well as Oper Loc Type (Operating Location type).

<img width="1237" alt="image" src="https://github.com/user-attachments/assets/8841c4b4-4fb7-4ee2-bbf0-b95fd2cb3a03" />

In this model, the hierarchy of Operating locations upto "Head Office" has "Authority Category" mapped to have HR, Accounts Employee to act as the approvers.

<img width="1239" alt="image" src="https://github.com/user-attachments/assets/76d76af2-9718-456e-aed5-fb8fe14c4349" />



The Oper Loc Authority is used in the workflow:

<img width="1436" alt="image" src="https://github.com/user-attachments/assets/e46c860a-aabc-42fc-a0b9-b79aaa4d8dfd" />

When this option is selected in the Workflow, the approver is selected dynamically based on the Authority Category selected employee mapped for the respective Operating Location.

The Operating Location Types are:

<img width="302" alt="image" src="https://github.com/user-attachments/assets/097494ed-792e-4aab-8746-0b459c171522" />

Authority Category:

<img width="418" alt="image" src="https://github.com/user-attachments/assets/642ad3b6-80de-43f1-b957-bfb69edf8db0" />


## 1.5 Delegation of authority
When you want to use the delegation of authority that varies from number of days or amount of approval this use this option e.g. an approver can approve max 7 days of leave.

<img width="1688" alt="image" src="https://github.com/user-attachments/assets/21443065-5a64-4ba1-b3c4-d5f52c0a6a16" />

There are three (3) related fields needs to be updated as circled in the above screen-shot:

1) Use delegation of authority
2) Limit amount field name
3) Limit amount (in the table) in the line items.




# 2.0 Workflow steps

<img width="2046" alt="image" src="https://github.com/user-attachments/assets/f2f6c31e-9119-422f-9caa-5f85ebec6856">

## 2.1 Configuration of workflow

Step name: Typically, checked by, approved by, etc.
### Workflow escalation type: 
Auto approve: after the leave time, the workflow will be automatically approved
Escalate to manager: After the lead time the workflow will be redirected to the approver's manager for approval
None: No action taken by the workflow systems automatically

### Lead-time days: 
Set lead-time in days for the step and this parameter is used with the Escalation option used as described above.

### Notification active:
Check this, if you want the workflow system automatically sends email notifications to the respective user with the link as described in the Notification schedule below.

### Notification schedule
Notification option can be selected one from the two options -
1) Instant: Immediately the respective document is submitted for approval.
2) Scheduled: The notification will be sent as a batch which is generally sent nightly

### Workflow link type
The workflow notification sent may have either of the following options:
1) Link to specific document to be approved
2) Link to list of documents to be approved 

Clicking the link will take the user directly to the respective document or list of documents to be approved.

### Workflow approvers:

The approvers can be one from many different groups e.g.
* Approver group
* Specific user
* Manager and higher levels according to the hierarchy

#### Approver group
When an Approver group is selected in a workflow, the users within the "Approval group" will automatically get the workflow task for approval. You may have noticed that there are several approvals required at the workflow screen, which indicates several approvers are required to complete the approval step. When the number of users approved is met, the workflow task will disappear from the workflow task-list of other users under the Approver group automatically.

#### Manager higher levels 
Approvers will be derived from the organizational hierarchy of the employee.

## 2.2 Email notifications setup

### 2.2.1 The following fields should be selected/checked as marked in the image:

<img width="1465" alt="image" src="https://github.com/user-attachments/assets/dbbeffd9-6412-4b9f-9609-d935765dbd1b" />

Notice that, there are two different options for the notification.
- At header level "Notify employee by Email". When checked, the respective employee will receive email notification when the application is approved, declined, returned for correction etc.
- At Workflow line level "Notification active". When checked, the respective approver of the workflow will receive email notification when an employee has submitted for approval.

When you activate the email notification option, make sure the respective Message Templates are created and mapped as explained in the following section.

### 2.2.2 Email template configuration
Your HCM System is coming with built-in engine to design and development of email template to suit your company needs. 

#### First Create the email templates or copy from inteacc's already developed templates (ask Inteacc team for assistance)

<img width="1510" alt="image" src="https://github.com/user-attachments/assets/294c65ee-7f7a-467c-9088-02afdaa78442" />


#### Create and Update the mapping of the templates for subject and body of the emails

<img width="1257" alt="image" src="https://github.com/user-attachments/assets/b0d7bea7-e016-4780-8f2d-c5453494bbe6" />


You're ready to run.

The details of the email template is provided in [section 10](https://github.com/inteacc/hrishelp/wiki/Workflow-management#10-message-templates)


# 3. SUBMIT FOR APPROVAL
Documents/Transactions are developed to be workflow relevant and a workflow is designed like above, as an employee end-user when you go to the screen, you will see the option to "Initiate Workflow" as indicated in the screenshot below:

<img width="1184" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/823ab14c-5bc1-472b-8b1f-ac0958aa425b">

# 4. APPROVER's SCREEN AND APPROVAL/REJECTION

You can open the workflow approval task screen from the menu within self-service or by clicking on the bell icon on the right-top corner of the screen.
<img width="2048" alt="image" src="https://github.com/user-attachments/assets/6a3a6b67-e790-424b-af95-850bd3dee164">

If you want to take your workflow action with comments select the marked button below to get the pop-up screen where you will get a few options to choose from.

<img width="1425" alt="image" src="https://github.com/user-attachments/assets/ab9e982e-ba25-4541-8b57-7d389f282608">

# 4.1 Display original document
From the approval screen you can display the original document e.g. Leave application, outstation duty application etc.

<img width="1761" alt="image" src="https://github.com/user-attachments/assets/774533c2-c0e3-4f1b-ab2f-1b8dd6987d9f">

Select the workflow and then click on the button "Show workflow task".

<img width="1767" alt="image" src="https://github.com/user-attachments/assets/6f0af297-b982-43f9-b5bf-6f814aaf9e6c">


## 4.2 Read-only
Once any document is in approval i.e. the status is APPROVAL_IN_PROGRESS the document will be always be read-only mode in order to keep consistency of the content when it was put in approval.


# 5. APPROVAL STATUS

Each detail screen has current status of the workflow with the persons approved, currently under whose approval and if there is any more approvers existing.

<img width="1418" alt="image" src="https://github.com/user-attachments/assets/4fb403f6-b7d1-4e84-af40-9740ad07c601">

# 6.0 WORKFLOW CONFIGURATION
Workflow can be configured in three different ways based on the needs of the company. 

1. A Common workflow for each category of document
1. Group of workflows applicable to one or more employee category
1. Workflow by leave/loan type

## 6.1 A Common workflow for each category of document
Simply create workflow for each category like below:
* Leave application
* Outstation duty
* Attend missed application
* etc.

<img width="1793" alt="image" src="https://github.com/user-attachments/assets/907dc55a-1caf-4481-9aed-4c9b003cf786">

When a new application is created by an employee, system automatically checks if there is any workflow defined for the Workflow Category

## 6.2 Group of workflows applicable to one or more employee category

First create a number of groups of workflows
<img width="1299" alt="image" src="https://github.com/user-attachments/assets/4038e66e-4604-48f3-a7df-b5d9a437a705">

Then assign the workflow groups to respective employee category

<img width="1799" alt="image" src="https://github.com/user-attachments/assets/f5ef4387-5ac6-42aa-9b85-aa37f5f4f56c">

When a workflow is triggered, the workflow is selected based on the WF category and the employee category associated.


## 6.3 Workflow by leave/loan type

Workflow can be optionally tagged by specific transaction category, for example -

Leave profile (by leave type)

<img width="1788" alt="image" src="https://github.com/user-attachments/assets/9bf10e27-a54f-4c74-8603-68fb2098a989">

If you leave the workflow field as indicated in the above screen, the default workflow will be used otherwise as selected.

Same to Loans, it can be selected by loan type.

<img width="1782" alt="image" src="https://github.com/user-attachments/assets/01924d5c-4e02-474f-acc4-d4f13026db5e">


# 7.0 Email notifications
You can activate email notification option in your Inteacc HCM systems with a very simple step:

## 7.1 Notification to applicants 
You may automatically send email notifications to applicants (employees) during the following events of each application when:

* Approved
* Returned for correction
* Declined

In order to activate, turn on the option in respective workflow as circled in the screenshot below

<img width="1247" alt="image" src="https://github.com/user-attachments/assets/fa80e9e2-c4e5-4aa2-abab-a77e7eca20be" />

The system will automatically start notifying.

The system will use Message Templates defined as explained in section 2.2 and 10 

## 7.3 Email history
You may check the email sending history and status below

System admin > Email > Email history

<img width="1253" alt="image" src="https://github.com/user-attachments/assets/500f6bc3-20d4-42a3-b220-dcf8abba50bf" />


# 10 Message Templates
Message templates are user definable from System Admin > Message Template > menu

* Workflow related message template - to approvers
* Workflow related message template - to applicants
* Escalation email to supervisor for the overdue Workflows


## 10.1 Workflow related message template - to approvers

### 10.1.01 Leave Approval Request

<img width="1198" alt="image" src="https://github.com/user-attachments/assets/08c5d500-cc6e-4c7f-befd-579e8682d900" />

Email Subject
```html
${leaveData.getValue("leaveTypeName")} request is waiting for your approval (PIN #${leaveData.getValue("employeeCode")}, Application ID #${leaveData.getValue("appNumber")})
```


Email body

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Leave Request</title>
</head>
<body style="margin: 0; padding: 0; font-family: Arial, Helvetica, sans-serif; color: #000000; text-align: left;">
  <table role="presentation" border="0" cellpadding="0" cellspacing="0" width="100%">
    <tr>
      <td align="left" style="padding: 20px;">
        <table role="presentation" border="0" cellpadding="0" cellspacing="0" width="600" style="width: 600px;">
          <tr>
            <td style="padding: 0; text-align: left;">
              <p>Dear ${approverEmployee.name},</p>
              <p>${leaveData.getValue("leaveTypeName")} request is waiting for your approval. Please find the details of the application below:</p>

              <!-- Applicant Details -->
              <h3 style="margin-bottom: 10px;">Applicant Details:</h3>
              <table role="presentation" border="0" cellpadding="5" cellspacing="0" width="100%">
                <tr>
                  <td width="30%" style="font-weight: bold;">Applicant</td>
                  <td>: ${leaveData.getValue("employeeName")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">PIN</td>
                  <td>: ${leaveData.getValue("employeeCode")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Designation</td>
                  <td>: ${leaveData.getValue("designationName")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Location</td>
                  <td>: ${leaveData.getValue("operLocName")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Project</td>
                  <td>: ${leaveData.getValue("sectionName")}</td>
                </tr>
              </table>

              <!-- Application Details -->
              <h3 style="margin-top: 30px; margin-bottom: 10px;">Application Details:</h3>
              <table role="presentation" border="0" cellpadding="5" cellspacing="0" width="100%">
                <tr>
                  <td width="30%" style="font-weight: bold;">Applied For</td>
                  <td>: ${leaveData.getValue("leaveTypeName")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Application Date</td>
                  <td>: ${leaveData.getValue("applicationDate")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">From Date</td>
                  <td>: ${leaveData.getValue("startDate")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">To Date</td>
                  <td>: ${leaveData.getValue("endDate")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Duration</td>
                  <td>: ${leaveData.getValue("totalDays")} Days</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Purpose</td>
                  <td>: ${leaveData.getValue("note")}</td>
                </tr>
              </table>

              <p style="margin-top: 30px;">
                Kindly <a href="${fullurl}" style="color: #1a0dab; white-space: nowrap;">click here</a> to take necessary actions.
              </p>


              <p style="font-size: 12px; color: #666;">**Note: This is an automatically generated email. Please do not reply.**</p>
            </td>
          </tr>
        </table>
      </td>
    </tr>
  </table>
</body>
</html>
```

### 10.1.02 Leave Withdrawal approval request

Subject template

```html
An withdrawal request of ${leaveData.getValue("leaveTypeName")} is waiting for your approval. (PIN #${leaveData.getValue("employeeCode")})
```


Body template
```html
<body style="box-sizing: border-box; margin: 0;"><meta charset="UTF-8"><title>Leave Request</title><table role="presentation" border="0" cellpadding="0" cellspacing="0" width="100%" style="box-sizing: border-box;"><tbody style="box-sizing: border-box;"><tr style="box-sizing: border-box;"><td align="left" id="ir8a" style="box-sizing: border-box; padding: 20px; color: black;"><table role="presentation" border="0" cellpadding="0" cellspacing="0" width="600" id="i3u73" style="box-sizing: border-box; width: 600px;"><tbody style="box-sizing: border-box;"><tr style="box-sizing: border-box;"><td id="iv9ek" style="box-sizing: border-box; padding: 0; text-align: left;" align="left"><p style="box-sizing: border-box;">Dear ${approverEmployee.name},</p><p id="izm79" style="box-sizing: border-box;">An withdrawal request of ${leaveData.getValue("leaveTypeName")} is waiting for your approval. Please find the details of the application below:</p><!-- Applicant Details --><h3 id="ia0w8" style="box-sizing: border-box; margin-bottom: 10px;">Applicant Details:</h3><table role="presentation" border="0" cellpadding="5" cellspacing="0" width="100%" style="box-sizing: border-box;"><tbody style="box-sizing: border-box;"><tr style="box-sizing: border-box;"><td width="30%" id="idkxe" style="box-sizing: border-box; font-weight: bold;">Applicant</td><td style="box-sizing: border-box;">: ${leaveData.getValue("employeeName")}</td></tr><tr style="box-sizing: border-box;"><td id="iftob" style="box-sizing: border-box; font-weight: bold;">PIN</td><td style="box-sizing: border-box;">: ${leaveData.getValue("employeeCode")}</td></tr><tr style="box-sizing: border-box;"><td id="ic6yi" style="box-sizing: border-box; font-weight: bold;">Designation</td><td style="box-sizing: border-box;">: ${leaveData.getValue("designationName")}</td></tr><tr style="box-sizing: border-box;"><td id="ip4rd" style="box-sizing: border-box; font-weight: bold;">Location</td><td style="box-sizing: border-box;">: ${leaveData.getValue("operLocName")}</td></tr><tr style="box-sizing: border-box;"><td id="ikjvw" style="box-sizing: border-box; font-weight: bold;">Project</td><td style="box-sizing: border-box;">: ${leaveData.getValue("sectionName")}</td></tr></tbody></table><!-- Application Details --><h3 id="i91mf" style="box-sizing: border-box; margin-top: 30px; margin-bottom: 10px;">Application Details:</h3><table role="presentation" border="0" cellpadding="5" cellspacing="0" width="100%" style="box-sizing: border-box;"><tbody style="box-sizing: border-box;"><tr style="box-sizing: border-box;"><td width="30%" id="iias2" style="box-sizing: border-box; font-weight: bold;">Applied For</td><td style="box-sizing: border-box;">: ${leaveData.getValue("leaveTypeName")}</td></tr><tr style="box-sizing: border-box;"><td id="iyzy5" style="box-sizing: border-box; font-weight: bold;">Applied Date</td><td style="box-sizing: border-box;">: ${leaveData.getValue("applicationDate")}</td></tr><tr style="box-sizing: border-box;"><td id="i64td" style="box-sizing: border-box; font-weight: bold;">From Date</td><td style="box-sizing: border-box;">: ${leaveData.getValue("startDate")}</td></tr><tr style="box-sizing: border-box;"><td id="iax6m" style="box-sizing: border-box; font-weight: bold;">To Date</td><td style="box-sizing: border-box;">: ${leaveData.getValue("endDate")}</td></tr><tr style="box-sizing: border-box;"><td id="irwy4" style="box-sizing: border-box; font-weight: bold;">Duration</td><td style="box-sizing: border-box;">: ${leaveData.getValue("totalDays")} Days</td></tr><tr style="box-sizing: border-box;"><td id="iqo4m" style="box-sizing: border-box; font-weight: bold;">Purpose</td><td style="box-sizing: border-box;">: ${leaveData.getValue("note")}</td></tr></tbody></table><p id="idac6" style="box-sizing: border-box; margin-top: 30px;">
                Kindly <a href="${fullurl}" id="ihyx3" style="box-sizing: border-box; color: #1a0dab; white-space: nowrap;">click here</a> to take necessary actions.
              </p><p id="i75qu" style="box-sizing: border-box; font-size: 12px; color: #666;">**Note: This is an automatically generated email. Please do not reply.**</p></td></tr></tbody></table></td></tr></tbody></table></body>
```

### 10.1.03 Loan approval request template

Subject

```html
Company loan application of type ${data.getValue("loanTypeName")} is waiting for your approval (PIN #${data.getValue("employeeCode")}, Application ID #${data.getValue("appNumber")})
```

Body

```html

<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Leave Request</title>
</head>
<body style="margin: 0; padding: 0; font-family: Arial, Helvetica, sans-serif; color: #000000; text-align: left;">
  <table role="presentation" border="0" cellpadding="0" cellspacing="0" width="100%">
    <tr>
      <td align="left" style="padding: 20px;">
        <table role="presentation" border="0" cellpadding="0" cellspacing="0" width="600" style="width: 600px;">
          <tr>
            <td style="padding: 0; text-align: left;">
              <p>Dear ${approverEmployee.name},</p>
              <p>${data.getValue("loanTypeName")} request is waiting for your approval. Please find the details of the application below:</p>

              <!-- Applicant Details -->
              <h3 style="margin-bottom: 10px;">Applicant Details:</h3>
              <table role="presentation" border="0" cellpadding="5" cellspacing="0" width="100%">
                <tr>
                  <td width="30%" style="font-weight: bold;">Applicant</td>
                  <td>: ${data.getValue("employeeName")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">PIN</td>
                  <td>: ${data.getValue("employeeCode")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Designation</td>
                  <td>: ${data.getValue("designationName")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Location</td>
                  <td>: ${data.getValue("operLocName")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Project</td>
                  <td>: ${data.getValue("sectionName")}</td>
                </tr>
              </table>

              <!-- Application Details -->
              <h3 style="margin-top: 30px; margin-bottom: 10px;">Application Details:</h3>
              <table role="presentation" border="0" cellpadding="5" cellspacing="0" width="100%">
                <tr>
                  <td width="30%" style="font-weight: bold;">Applied For</td>
                  <td>: ${data.getValue("loanTypeName")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Applied Date</td>
                  <td>: ${data.getValue("applicationDate")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Loan Amount</td>
                  <td>: ${data.getValue("loanAmount")} Tk</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Number of Installments</td>
                  <td>: ${data.getValue("numberOfInstallments")}</td>
                </tr>
                <tr>
                  <td style="font-weight: bold;">Monthly Installment Amount</td>
                  <td>: ${data.getValue("monthlyInstallmentAmt")} Tk</td>
                </tr>
              </table>

              <p style="margin-top: 30px;">
                Kindly <a href="${fullurl}" style="color: #1a0dab; white-space: nowrap;">click here</a> to take necessary actions.
              </p>


              <p style="font-size: 12px; color: #666;">**Note: This is an automatically generated email. Please do not reply.**</p>
            </td>
          </tr>
        </table>
      </td>
    </tr>
  </table>
</body>
</html>

```

### 10.1.04 Work from Anywhere application approval request template

Subject
```html
A work from anywhere request awaiting your approval (PIN #${workAwayData.getValue("employeeCode")} Application ID #${workAwayData.getValue("docNo")})

```

Body
```html
<body style="box-sizing: border-box; margin: 0;"><meta charset="UTF-8"><title>Work Away Request</title><table role="presentation" border="0" cellpadding="0" cellspacing="0" width="100%" id="i2k6" style="box-sizing: border-box;"><tbody id="igvv" style="box-sizing: border-box;"><tr id="i1ey" style="box-sizing: border-box;"><td align="left" id="ibrd" style="box-sizing: border-box; padding: 20px; color: black;"><table role="presentation" border="0" cellpadding="0" cellspacing="0" width="600" id="iqbtm" style="box-sizing: border-box; width: 600px;"><tbody id="imrvi" style="box-sizing: border-box;"><tr id="ivncx" style="box-sizing: border-box;"><td align="left" id="iafh2" style="box-sizing: border-box; padding: 0; text-align: left;"><p id="iph4p" style="box-sizing: border-box;">Dear ${approverEmployee.name},</p><p id="ighij" style="box-sizing: border-box; color: black;">A work from anywhere application is waiting for your approval. Please find the details of the application below:</p><!-- Applicant Details --><h3 id="ib3ah" style="box-sizing: border-box; margin-bottom: 10px;">Applicant Details:</h3><table role="presentation" border="0" cellpadding="5" cellspacing="0" width="100%" id="i0lp8" style="box-sizing: border-box;"><tbody id="ic5rf" style="box-sizing: border-box;"><tr id="ia8vg" style="box-sizing: border-box;"><td width="30%" id="i1eg6" style="box-sizing: border-box; font-weight: bold;">Applicant Name</td><td id="i29wn" style="box-sizing: border-box;">: ${workAwayData.getValue("employeeName")}</td></tr><tr id="i6man" style="box-sizing: border-box;"><td id="i2f7a" style="box-sizing: border-box; font-weight: bold;">Applicant PIN</td><td id="itzv6" style="box-sizing: border-box;">: ${workAwayData.getValue("employeeCode")}</td></tr><tr id="i4y5w" style="box-sizing: border-box;"><td id="i6foj" style="box-sizing: border-box; font-weight: bold;">Designation</td><td id="iouz3" style="box-sizing: border-box;">: ${workAwayData.getValue("designationName")}</td></tr><tr id="ie6fg" style="box-sizing: border-box;"><td id="iycz6" style="box-sizing: border-box; font-weight: bold;">Location</td><td id="ib6vf" style="box-sizing: border-box;">: ${workAwayData.getValue("operLocName")}</td></tr><tr id="i34yc" style="box-sizing: border-box;"><td id="iw2ol" style="box-sizing: border-box; font-weight: bold;">Project</td><td id="i0fc9" style="box-sizing: border-box;">: ${workAwayData.getValue("sectionName")}</td></tr></tbody></table><!-- Application Details --><h3 id="iylxt" style="box-sizing: border-box; margin-top: 30px; margin-bottom: 10px;">Application Details:</h3><table role="presentation" border="0" cellpadding="5" cellspacing="0" width="100%" id="ixivf" style="box-sizing: border-box;"><tbody id="il09f" style="box-sizing: border-box;"><tr id="iwglg" style="box-sizing: border-box;"><td width="30%" id="idi4z" style="box-sizing: border-box; font-weight: bold;">From Date</td><td id="i9qms" style="box-sizing: border-box;">: ${workAwayData.getValue("fromDate")}</td></tr><tr id="ipl0u" style="box-sizing: border-box;"><td id="ig953" style="box-sizing: border-box; font-weight: bold;">To Date</td><td id="iht2k" style="box-sizing: border-box;">: ${workAwayData.getValue("toDate")}</td></tr><tr id="igfk7" style="box-sizing: border-box;"><td id="i62eu" style="box-sizing: border-box; font-weight: bold;">Duration</td><td id="ibpxk" style="box-sizing: border-box;">: ${workAwayData.getValue("totalDays")} Days</td></tr><tr id="i854i" style="box-sizing: border-box;"><td id="iv2ne" style="box-sizing: border-box; font-weight: bold;">Deliverables</td><td id="ifuku" style="box-sizing: border-box;">: ${workAwayData.getValue("deliverables")}</td></tr></tbody></table><p id="imd27" style="box-sizing: border-box; margin-top: 30px;">
                    Kindly <a href="${fullurl}" id="iekxk" style="box-sizing: border-box; color: #1a0dab; white-space: nowrap;">click here</a> to take necessary actions.
                  </p><p id="isehk" style="box-sizing: border-box; font-size: 12px; color: #666;">
                    **Note: This is an automatically generated email. Please do not reply.**
                  </p></td></tr></tbody></table></td></tr></tbody></table>f</body>

```



## 10.02 Workflow related message template - to applicants

## 10.03 Escalation email to supervisor for the overdue Workflows

 



