## Hiring management overview:

<img width="1709" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/8ce1b543-42c9-4dab-8174-60efa6bfdb62">


# 1.0 Job Position

## 1.1 Job Position Budget
The budgeting approval process for manpower of budgeted year(s). In this process the positions are budgeted by Job profile with budget amount.

The application can be submitted by the respective department or it can be submitted by HR on their behalf. In both cases, workflow for approval will be triggered for approval.

<img width="1232" alt="image" src="https://github.com/user-attachments/assets/3240f433-4f52-418a-a78c-f8f75907c624" />

Create related workflow before the workflow option is automatically activated.


## 1.2 Job Position
Job Positions and it's vacancy is the starting point of hiring. The position can be a new position or vacant. After the Position budget is approved, you can create the Job Position from Organization menu.

<img width="1268" alt="image" src="https://github.com/user-attachments/assets/a8e87d44-847a-4c6a-856b-313528a7a867" />

Once the Job Position is approved, it is ready for filling in (Hiring).


# 2.0 Hiring Request
If there is any position's status is vacant, hiring request can be submitted.

<img width="1468" alt="image" src="https://github.com/user-attachments/assets/16418b10-0b9c-488d-9a85-f4ea9d2232c5" />

On the left-side table, the list shows all the positions vacant. Select a Job position and click "Hiring Request" to populate the hiring request automatically.


# 3.0 Hiring plan
Inteacc HCM Hiring system has a planning engine to automatically generate the hiring plan with pre-defined rules and standards of the company. 


![hiringPlan](https://github.com/inteacc/hrishelp/assets/96451852/ca7d63b9-8341-4a3f-ab9f-d182983dee5f)

This plan can be fine-tuned by the authorized user.

<img width="1786" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/17621480-bf34-4ca5-aafc-5e73eb7d986f">


# 4.0 Hiring Process Tracking


Hiring process tracking is driven by the **On/Offboard Activity**, **On/Offboard Checklist**, **Process Map**, and **Employee On/Offboard Activity Status** setup.

This setup controls which activities are generated for an employee, who owns each activity, when each activity should start and finish, and how the activity moves through the task status lifecycle.

## 4.1 Activity setup

Create the activity master from the **On/Offboard Activities** screen.

Each activity is defined as either:

- **Onboard**
- **Offboard**

For hiring, the system uses activities marked as **Onboard**.

An activity can be configured as a normal activity or as an interview-related activity. If the activity is interview-related, an interview profile can be assigned in the checklist line.

Activities also define how sequencing works:

- **Depend on effective date**: the activity schedule is based on a key date, such as planned joining date for onboarding.
- **Depend on other activities**: the activity can start only after the selected predecessor activities are completed.

If an activity depends on other activities, add the predecessor activities in the dependent activity list.

## 4.2 Checklist setup

Create the process template from the **On/Offboard Checklists** screen.

Menu path: Master data > Organization / On/Offboard checklist

<img width="1261" alt="image" src="https://github.com/user-attachments/assets/b7857896-640d-456c-8249-1d7ea3fd3d86" />

For hiring onboarding, create a checklist with **Onboard** type. Add the checklist lines in the required sequence.

Each checklist line defines:

- The onboarding activity to perform.
- The sequence of the activity.
- The standard duration in days.
- The days from the previous activity or base date.
- The action owner.
- The interview profile, if the activity is interview-related.

The checklist line timing is used to calculate planned start and planned finish dates when employee activity status records are generated.

## 4.3 Process map setup

Use the **Onboard Process Map** screen to connect an onboarding checklist with the employee group and company.

The onboard process map is maintained by:

- Company
- Employee group
- Onboard checklist

Click **Refresh** to create missing company and employee group combinations. Then use **Update** to assign the correct onboard checklist to the selected process map rows.

During hiring, the system uses this map to decide which onboarding checklist should be generated for the appointed employee.

## 4.4 Activity status generation

When a **Job Appointment** is saved, the system checks the appointed employee’s company and employee group.

If an **Onboard Process Map** exists for that company and employee group, and the map has an onboard checklist assigned, the system loads the checklist lines and creates employee-specific activity status records.

Each generated activity status record is linked with:

- Employee profile
- Onboard activity
- Onboard type
- Action owner
- Interview profile, if applicable
- Planned start date
- Planned finish date
- Task status

If the activity depends on other activities, the task status is set to **Waiting for other action**.

If the activity does not depend on other activities, the task status is set to **Ready to start**.

If the employee profile has a planned joining date, the system calculates planned dates from that planned joining date, the checklist line offset, and the standard duration.

After onboarding activity status records are generated, the related job appointment is marked as **Onboard planned**.

## 4.5 Activity status tracking

Use the **Employee On/Offboard Activity Status** screen to track the generated hiring onboarding tasks.

The task status lifecycle is:

- **Waiting for other action**
- **Ready to start**
- **In progress**
- **Complete**

When an action owner starts a ready task, the system changes the task status to **In progress** and sets the actual start date.

When a task is completed, the system sets the actual finish date, changes the task status to **Complete**, and stores the username of the user who completed it.

If a completed task is a predecessor for other activities, the system checks the dependent activities. When all predecessor activities are complete, the dependent task is moved to **Ready to start**.

The system can also recalculate the dependent task’s planned start and planned finish dates from the latest predecessor finish date, the checklist line offset, and the standard duration.

### Role-based tracking

The activity status screen supports different tracking views depending on the user role.

- **Action owner** can start and update assigned tasks.
- **Manager** can assign or review tasks for employees under the manager.
- **HR business partner** can track tasks for employees under the HRBP scope.
- **HR** can track tasks for authorized companies.

The screen can be filtered by task status so users can focus on waiting, ready, in-progress, or completed activities


# 5.0 Interview and assessment

## 5.1 Interview schedule

Schedule interviews for the short-listed candidates. When you select a hiring request, the system will automatically select the right next hiring plan step as well as load all the short-listed applicants to set the interview date-time.

![InterviewSchedule](https://github.com/inteacc/hrishelp/assets/96451852/5f210256-41ec-4da3-9171-67f2d9ceeec3)



To select interviewers, select the tab "Interviewers" and click the selection button which will show up the interviewers. You can select one or many by clicking the checkbox and hitting OK to populate them all in the interview of the interview schedule.



## 5.2 Interview - Assessment
The concept is, that the interviewers will log in to the Inteacc HR system when interviewing and update the scores in real time.


![interview_assessment](https://github.com/inteacc/hrishelp/assets/96451852/c6b32c7b-9b9d-40c2-921c-942c03560f24)


When the score in qualitative assessment is done by the interviewer, the software system automatically calculates the total score in real time.

# 6.0 Selection

## 6.1 Selection process
<img width="1973" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/7f584bb6-01b5-4b15-b9fd-fe31d2734686">

For selection, you will find an Edit button to select the candidate and update the decision. If you select the candidate this edit button will be editable click it to open a dialog to edit

The candidates will be selected or put in pipelines (waiting list) from the next best candidates so that in case the selected candidate refuses to accept the job offer, the management can select from the pipelines.

## 6.2 Approval of selected candidates


After the selection decision is completed, the selected candidates must be approved before the hiring process continues to job offer and appointment.

### Selection record

Open the **Selections** screen and select the required selection record.

The selection record contains:

| Field | Description |
| --- | --- |
| Selection no | Auto-generated selection number |
| Selection date | Date of the selection record |
| Hiring request | Hiring request linked with the selection |
| Hiring plan | Hiring plan linked with the selection |
| Pipeline selection | Indicates whether this is a pipeline selection |
| Process state | Current approval status of the selection |

### Candidate lines

Each candidate line contains:

| Field | Description |
| --- | --- |
| Job application | Candidate application record |
| Hiring request line | Position/request line for which the candidate is selected |
| Selection decision | Final selection, pipeline, or rejected |
| Score | Average interview assessment score |
| Selection date | Candidate selection date |
| Salary amount | Proposed salary amount |
| Other benefits | Proposed benefits or additional offer details |
| Comment | Selection notes or remarks |
| Job offer | Linked job offer, if created |
| Job appointment | Linked job appointment, if created |

### Selection decisions

| Decision | Meaning |
| --- | --- |
| Final selection | Candidate is selected for the position |
| Pipeline | Candidate is kept in the waiting list for later use if the selected candidate declines or does not continue |
| Rejected | Candidate is not selected |

### Validation rules

Before saving, the system validates the candidate lines:

- A candidate marked as **Final selection** must be linked with a hiring request line.
- The system does not allow more than one **Final selection** candidate for the same hiring request line.
- Candidate lines must have a valid hiring request line and selection decision.

### Direct approval

If workflow is not used, approval can be completed directly from the **Selections** list.

Steps:

1. Open the **Selections** screen.
2. Select a selection record with **Draft** process state.
3. Click **Approve**.
4. The system changes the process state from **Draft** to **Approved**.

### Workflow approval

If an **Employee Selection** workflow is configured, approval is completed through workflow.

Steps:

1. Open the selection record.
2. Review the candidate lines and selection decisions.
3. Click **Initiate Workflow**.
4. The system creates workflow tasks for the configured approvers.
5. The process state changes to **Approval in Progress**.
6. While the workflow is in progress, the selection record becomes read-only.
7. The workflow task table shows assigned approvers, task status, action date, comments, and workflow status.
8. After workflow completion, the selection is approved through the workflow process.

### System updates after selection

When a non-pipeline selection is created, the system links the selection with the related hiring request.

When a candidate is linked to a hiring request line, the system also updates that hiring request line with the selected candidate.

If all hiring request lines under the hiring request have selected candidates, the system closes the hiring request for further selection and hiring plan generation


# 7.0 Job Offer and Job Appointment


## 7.1 Job offer

After the selected candidate is approved, HR can create the job offer from the **Job Offers** screen.

### Create job offer

Click **Create** to open a new job offer. Select the company first, then select the approved candidate from the **Selection candidate** field.

The system only loads candidates whose selection is already **Approved** and whose selection decision is **Final selection**.

When the selection candidate is selected, the system automatically fills in the candidate name, hiring request line, negotiated salary, and other benefit information from the selection record.

When the hiring request line is selected, the system fills in the company, operating location, and department from the related job position.

Review the offer information and enter the required offer details, such as employee grade, sub grade, total annual salary, monthly gross salary, other benefits, and last joining date. Additional benefit lines can be added from the benefit table if required.

### Save job offer

New job offers are created with **Not offered yet** status and **Approved** process state.

After saving the job offer, the system links the offer with the selected candidate and also updates the related hiring request line with the job offer information.

### Generate offer letter

To generate the offer letter:

1. Go to the **Job Offers** list.
2. Select the job offer.
3. Click **Offer Letter**.

### Update offer status

After the offer is communicated to the candidate, use **Update Offer Status** from the **Job Offers** list to update the candidate response.

The available statuses are:

- **Not offered yet**
- **Offered**
- **Accepted**
- **Joined**
- **Declined**

A status note can also be entered during this update.

### Next steps

If the candidate accepts the offer, the offer can be used for employee profile creation and then job appointment.

If the candidate declines the offer, the system removes the selected candidate from the hiring request line. If pipeline candidates are available, the hiring request is opened for pipeline selection. If no pipeline candidate is available, the hiring request is opened for a new hiring plan


## 7.2 Job Offer approval

Job offer approval is managed through the job offer **Process state**. A new job offer is created in **Draft** state.

If a **Job Offer** workflow is configured, the job offer must be submitted to workflow for approval. If no Job Offer workflow is configured, the job offer can be approved directly from the **Job Offers** list.

### Workflow approval

Open the job offer record and review the offer details.

Click **Initiate Workflow** to submit the job offer for approval. The system saves the job offer, creates workflow tasks for the configured approvers, and changes the process state to **Approval in Progress**.

While the job offer is in **Approval in Progress** state, the job offer record becomes read-only. The workflow task table shows the approval steps, approvers, task status, action date, comments, and workflow status.

After the workflow is completed, the job offer process state becomes **Approved**.

### Direct approval

If no **Job Offer** workflow is configured, the system shows the **Approve** action in the **Job Offers** list.

To approve directly:

1. Open the **Job Offers** screen.
2. Select a job offer in **Draft** state.
3. Click **Approve**.
4. The system changes the process state from **Draft** to **Approved**.

### After approval

After the job offer is approved, HR can generate the offer letter and communicate the offer to the candidate.

The next step is to update the offer status from the **Job Offers** list using **Update Offer Status**. The offer status can be updated as **Offered**, **Accepted**, **Declined**, or other available offer statuses based on the candidate response.

If the candidate accepts the offer, the offer can be used to create the employee profile and job appointment. If the candidate declines the offer, the system removes the selected candidate from the hiring request line and reopens the hiring request for pipeline selection or a new hiring plan, depending on whether pipeline candidates are available



## 7.3 Job Appointment

Job appointment is created after the candidate accepts the job offer and the employee profile is created.

From the **Job Offers** screen, select the accepted job offer and click **Create Job Appointment**. The system allows job appointment creation only when the job offer status is **Accepted**.

Before creating the job appointment, the employee profile must already exist. If the employee profile is not created, the system shows a message to create the employee profile first.

### Create job appointment

To create the job appointment:

1. Open the **Job Offers** screen.
2. Select the job offer.
3. Make sure the job offer status is **Accepted**.
4. Make sure the employee profile is already created.
5. Click **Create Job Appointment**.
6. Review the appointment information.
7. Save the job appointment.

When the job appointment is created from the job offer, the system automatically fills in the job offer, employee profile, company, appointment date, hiring request line, onboarding planned status, and selected candidate.

### System updates after saving

After the job appointment is saved, the system automatically generates the appointment number.

The system also updates the related records:

- The selected candidate is linked with the job appointment.
- The employee profile is marked as job appointment issued.
- The hiring request line is linked with the job appointment.

### Onboarding link

When the job appointment is saved, the system checks the hiring rule configuration for the employee’s job profile.

If an onboarding checklist profile is configured in the hiring rule, the system prepares onboarding checklist information for the appointed employee.

### Job Appointments screen

The **Job Appointments** screen is used to view and maintain created job appointments. The list shows the appointment number, appointment date, hiring request line, company, and onboarding planned status


# 8.0 On-boarding

Onboarding starts after the job appointment is issued. The onboarding process is controlled by onboarding checklist setup and employee onboarding checklist records.

## 8.1 Onboarding configuration

Before onboarding can be tracked for employees, configure the onboarding checklist master data.

Create the onboarding activities from the **Onboard Activities** screen. Each activity represents one onboarding item, such as asset handover, document collection, access setup, or orientation. An activity can also be marked as equipment-related if applicable.

Create onboarding checklist timing from the **Onboard Chklist Times** screen. The timing defines how many days from the planned hire or joining date the activity should be completed.

Create an onboarding checklist profile from the **Onboard Chklist Profiles** screen. Add the required onboarding checklist lines under the profile. Each line connects an onboarding activity with its timing, action owner, additional information, and active status.

The onboarding checklist profile is then linked with the hiring configuration. When onboarding is created for an employee, the system uses the configured checklist profile to prepare the employee’s onboarding task lines.

## 8.2 Onboarding task generation

Open the **Onboard checklist for employees** screen and create a new onboarding checklist for the appointed employee.

Select the job appointment. The system fills the employee profile from the job appointment and sets the planned joining date from the employee profile.

After the job appointment and planned joining date are available, click **Refresh** in the checklist line table. The system loads the onboarding checklist lines from the configured checklist profile and creates employee-specific onboarding task lines.

For each generated line, the system calculates the planned completion date from the planned joining date and the checklist timing setup. If an action owner is configured in the checklist line, the system also assigns that owner to the employee onboarding task line.

When the employee onboarding checklist is saved, the system generates an onboarding activity number and marks the related job appointment as **Onboard planned**.

## 8.3 Onboarding task tracking

Use the **Onboard checklist for employees** screen to track onboarding tasks for the appointed employee.

Each onboarding task line represents one activity that must be completed for the employee. The checklist line shows the onboarding activity, description, action owner, planned completion date, actual completion date, and assigned owner.

To update task progress, open the employee onboarding checklist and edit the relevant checklist line. Enter the actual completion date when the task is completed. The checklist can be saved and updated as onboarding progresses.

When onboarding is fully completed, update the onboarding completion date in the employee onboarding checklist header.

If the employee onboarding checklist is deleted, the system resets the related job appointment so that **Onboard planned** is no longer marked.

## 8.4 Joining report

The joining report is recorded from the **Hired joining reports** screen.

Create a joining report when the appointed employee actually joins. Select the employee profile and enter the actual joining date. The system generates the joining report number and report date when the record is saved.

After the joining report is saved, the system updates the employee profile with the actual joining date and changes the employee status to **Active employment**. The system also updates the employee’s job position as filled.

If a joining report is deleted, the system reverses the joining update. The employee profile is returned to **Not joined yet**, the actual joining date is cleared, and the job position is moved back to fill-in-progress status.




# 20.0 Master Data and Systems Configuration

## 20.1 Hiring Process Design

### 20.1.1 Hiring Step
Different steps of any hiring processes are defined as first step. These hiring steps can be used in one or multiple "Hiring Processes" you may have to suite the process needs of different employee categories in your organization.

<img width="1265" alt="image" src="https://github.com/user-attachments/assets/575c48c5-7ab0-49f8-bdda-bf713bcd9da5" />

Check if the process step is an interview/test step where the system will automatically activate necessary options. On the other hand, check if the process is an approval step.

Typical hiring steps are:
* Job advertisement / announcement
* Application receiving
* Application review and short-listing
* Interview schedule - it can be multiple e.g. written, oral, practical test etc.
* Selection
* Job offer
* Job Appointment



### 20.1.2 Assessment Criteria
Create assessment criteria under different assessment criteria categories.

#### Assessment Criteria Category - examples

<img width="861" height="312" alt="image" src="https://github.com/user-attachments/assets/d7af3525-c3a3-43fc-ab02-c4cf25571fcc" />

#### Assessment Criteria - examples

<img width="1260" height="297" alt="image" src="https://github.com/user-attachments/assets/3e19eea6-0b2e-4aff-a45a-39e24b5a000a" />

Find below some examples of Assessment criteria. Note that, not necessarily all of them has to be included in a hiring process. It will depend on the target group of the job position(s) for which the hiring process is designed.


| Category                       | Assessment Criteria          | Description / Examples                                                                 |
|--------------------------------|------------------------------|----------------------------------------------------------------------------------------|
| **Skills & Competency**        | Technical Skills             | Proficiency in tools, programming languages, machinery, or systems relevant to the role. |
|                                | Job-Specific Knowledge       | Understanding of industry standards, regulations, or subject matter expertise.         |
|                                | Problem-Solving Ability      | Capability to analyze situations and provide effective solutions.                      |
|                                | Analytical Skills            | Ability to interpret data, identify trends, and make data-driven decisions.            |
|                                | Creativity & Innovation      | Generating new ideas or approaches to improve processes or products.                   |
| **Experience & Qualification** | Educational Background       | Degree level, certifications, or specialized training.                                 |
|                                | Years of Relevant Experience | Direct experience in similar roles or industries.                                      |
|                                | Project Portfolio            | Demonstrated track record through past projects or case studies.                        |
|                                | Achievements & Awards        | Recognitions, publications, or patents in the field.                                   |
| **Behavioral & Personality**   | Communication Skills         | Verbal, written, and presentation abilities.                                           |
|                                | Teamwork & Collaboration     | Ability to work effectively with others.                                               |
|                                | Leadership Potential         | Experience in managing teams or projects.                                              |
|                                | Adaptability                 | Flexibility in handling change or unexpected challenges.                               |
|                                | Work Ethic & Reliability     | Consistency, punctuality, and dependability.                                           |
| **Cultural & Organizational Fit** | Alignment with Company Values | Shared beliefs, ethics, and alignment with organizational mission.                     |
|                                | Customer Orientation         | Commitment to client satisfaction.                                                     |
|                                | Workplace Behavior           | Professional conduct, inclusivity, and respect for diversity.                          |
| **Assessment & Test-Based**    | Aptitude Test Score          | Cognitive ability, logical reasoning, or numerical analysis.                           |
|                                | Personality Assessment       | MBTI, DISC, Big Five, or similar profiling tools.                                      |
|                                | Technical Test Performance   | Coding challenge, simulation, or hands-on task performance.                            |
|                                | Case Study / Role Play       | Evaluation through real-world or hypothetical scenarios.                               |
|                                | Language Proficiency         | TOEFL, IELTS, or internal communication skill tests.                                   |
| **Compliance & Eligibility**   | Legal Work Eligibility       | Work permits, visa status, and compliance with employment laws.                        |
|                                | Background Verification      | Education, employment, and criminal record checks.                                     |
|                                | Health & Safety Compliance   | Medical fitness, safety certifications, and job-specific safety requirements.          |



### 20.1.3 Competency
Define different competency under different competency categories and define respective skill levels.

### 20.1.4 Interview profile

Create different interview profile in order to guide the interviewers structurally.

<img width="1268" alt="image" src="https://github.com/user-attachments/assets/a1138f62-cc2b-468f-89a9-d962b18a5a56" />


### 20.1.2 