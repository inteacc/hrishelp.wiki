# 1.0 Introduction
The purpose of Message Template is to extend option to users tailor different messages (e.g. email) generated from this system automatically.

<img width="838" height="168" alt="image" src="https://github.com/user-attachments/assets/444575f3-4172-4baf-b2d4-46179847d1f0" />

There is a built-in tool exists to design the messages templates and integrated within different processes.

## 1.1 Message Template tool
Path: System admin > Message template >

## 1.2 Message Template
Create and maintain message templates. Generally 2 templates, 1 for Subject and 1 for body of the messages.

<img width="1512" alt="image" src="https://github.com/user-attachments/assets/cfd65884-605b-487b-acea-37a04c37bfa7" />


## 1.3 Template Group
Option to organize the template by group e.g. Leave, Attendance, Provident fund etc.

<img width="1314" alt="image" src="https://github.com/user-attachments/assets/a8e4acc5-9211-4633-ad0c-21c6b264315c" />


## 1.4 Template Mapping
After the Message templates are created, we have to map them to different message categories in order to let system pick the appropriate template for different email message generation automatically.

<img width="1511" alt="image" src="https://github.com/user-attachments/assets/924d4b1d-248c-4f64-a3c6-4679c5bd3d56" />


# 2.0 Message Templates - additional classifications
Message templates are user definable from System Admin > Message Template > menu

* Workflow related message template - to approvers
* Workflow related message template - to applicants
* Other standalone templates e.g. Escalation email to supervisor for the overdue Workflows


# 3 Workflow related message template - to approvers

## 3.1 Leave Approval Request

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

## 3.02 Leave Withdrawal approval request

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

## 3.03 Loan approval request template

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

## 3.04 Work from Anywhere application approval request template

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


# 3.10 Employee Separation

Available fields:

`${data.separationNo}`
`${data.separationDate}`
`${data.reference}`
`${data.separationType}        <#-- mapped label if possible -->`
`${data.acceptanceDate}`
`${data.separationDueDate}`
`${data.effectiveDate}`
`${data.lastWorkingDate}`
`${data.readyForFinalSettle}`
`${data.withoutClearFs}`
`${data.processState}`

`${data.employeeName}`
`${data.employeeCode}`
`${data.emailCompany}`

`${data.companyName}`
`${data.departmentName}`
`${data.sectionName}`
`${data.designationName}`
`${data.operLocName}`



# 4.0 Workflow related message template - to applicants


# 5.0 Other templates

## 5.1 Escalation email to supervisor for the overdue Workflows



