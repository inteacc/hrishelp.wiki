
# 1 - Security


The security subsystem provides an easily configurable access control mechanism for your application. It is based on Spring Security and adds the following features:

    Integration with your data model.

        Permissions to invoke CRUD operations on entities and to view/modify specific entity attributes. For example, a user can view documents, but cannot create, update, or delete them, and can view all document attributes except amount.

        Row-level access control restricts access to individual entity instances. For example, users can view documents that have been created in their department only.

    Integration with UI.

        Permissions to open UI views and see main menu items.

        If a visual component like Text Field is bound to an entity attribute, it automatically becomes read-only or hidden depending on the current user rights to the attribute. Table actions are disabled if the corresponding CRUD operations are denied for the user.

    Declarative definition of roles and permissions using annotated Java interfaces.

    Ability to define roles and permissions at runtime and store them in the database.

    User interface for viewing roles and permissions, assigning roles to users, and for creating runtime roles.


A short demo video:

GMT20241219-023237_Recording_2048x1152_Security role.mp4



Roles and Policies
Below is a diagram that shows relationship between users, roles and policies.

![image](https://github.com/user-attachments/assets/b55af6f8-d44e-41c1-a8d6-adeaf6724867)


A user can have multiple roles of two distinct types: resource and row-level.

Resource roles - give users permissions to specific objects and operations, that are denied by default. A user without resource roles has no permissions and cannot access the system.

Row-level roles - in contrast, restrict access to particular entity instances. A user without row-level roles has access to all instances of an entity (if it is permitted by resource roles).

Each role can define policies of different types. Policies specify a target object (a resource for resource permissions, an entity instance or group of instances for row-level policies) and a permission or restriction to apply to this object.

![image](https://github.com/user-attachments/assets/7d2d3250-2a1f-4bfd-89cf-4fa3f136d1a0)


## 1.1 User creation

Menu path: System admin > User admin > User list

The screen shows list of employee (left) for which user is not yet created while the list on the right shows the existing users.

<img width="1630" alt="image" src="https://github.com/user-attachments/assets/37527253-0c51-4f83-a555-e88c894155d0" />

If you want to select more than 50 employees to create the users, change the page size as appropriate and select to create.


### User creation from Employees

User creation is made very simple - Select the employee(s) for which you want to create user and click the "Create user" button. 
This will do the following:
* Create the user with all related user info
* The default info will be employee code as user ID, last name as password
* This creation process will also assign the default Role of users that has role code "EMPLOYEE_USER_DEFAULT_ROLE_CODE"

### User creation without employee selection
You can also create users one by one from the "Create" button above the user list (right-hand side).

<img width="1757" alt="image" src="https://github.com/user-attachments/assets/4fe125b3-c96b-49c1-ba23-e4de82702253" />

## 1.2 User role assignment
After the user is created, you can assign one or multiple roles to the user. You can assign roles from Resource role to multiple users or Users to multiple roles as you may prefer.

<img width="1758" alt="image" src="https://github.com/user-attachments/assets/76504c1e-d056-4869-9d2e-0cc75e1152bf" />

Select the employee and click "Role assignment".

This will show the role assignment screen from where you click on "Add" button for "Resource role" or "Row level role" and select from there.

<img width="1755" alt="image" src="https://github.com/user-attachments/assets/48804cf0-5388-4fcb-a32d-874a25c95349" />


# 2 - Security and user access management

## 2.1 User roles

User roles and business user roles are defined by the system administrator of the Inteacc HCM application. 

There are two types of roles you can create -
1) Resource roles
2) Row-level roles

The resource roles may contain one or more child resource roles. This is done mainly in two steps depending on how many hierarchies you choose to build on the user access management since a child resource role may contain children resource roles.

* Resource role: This is created for individual transactions with full or sub-section of access privilege.
* Resource role with children resource roles: One or more user roles can be used to create such roles.

Roles and users
<img width="988" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/6e28595a-a94d-413a-8cd3-8ca21686c23f">

## 2.2 Resource role

<img width="1788" alt="image" src="https://github.com/user-attachments/assets/f6306632-2e63-40af-92fa-c4e35f758841" />

A Resource role may have child roles as well as have it's own access definition to different elements of access like Menu, View, Entity (Table), Attributes (Fields) etc.

<img width="1791" alt="image" src="https://github.com/user-attachments/assets/ee281726-6932-4ccc-9abc-f2fa6742887e" />

In order to automatically assign the default resource role to any new users, create a default user resource role with role code "EMPLOYEE_USER_DEFAULT_ROLE_CODE" -

<img width="1754" alt="image" src="https://github.com/user-attachments/assets/2c856a88-4bb7-4102-9739-3c67b501ba8b" />


### 2.2.1 Menu policy 

Select the "Menu policy" from the Create button, the menu selection option will be popped up as below from where select the menu from context sensitive pull-down menu.

<img width="1792" alt="image" src="https://github.com/user-attachments/assets/af7659f3-7797-4be2-aac3-5cb5602c58c8" />

When you select menu policy, apart from selecting the menu itself, check "Grant access to the view". 

<img width="517" alt="image" src="https://github.com/user-attachments/assets/a4d254ad-9b7a-461d-aab5-5f91a951d33e" />

This will also include the respective list screen that is called by the menu.

### 2.2.2 View policy
Use this option to authorize, mostly the detail; but of course any other view (screen) can be authorized.

<img width="514" alt="image" src="https://github.com/user-attachments/assets/75493968-e15a-483d-ad91-6e9e3a55bebb" />

In case you select the view, the checkbox "Grant access to the menu item" is not relevant.

### 2.2.3 Entity policy

Each view (screen) may have one or many Entities (e.g. database tables) associated. Therefore, when you give access to the view, we need to given access to the Entities too.

<img width="514" alt="image" src="https://github.com/user-attachments/assets/4a16909a-64a4-45a5-9eae-7dbf59ac46e8" />

In this example of Leave application detail screen, there are several Entities (tables) access needed e.g. hr_LeaveApplication, hr_LeaveApplicationLine, hr_LeaveAppliType, hr_LeaveApplicationLine, etc.

Based on how you want the role accesses to the Entities, select CRUD (Create, Read, Update, Delete) options.

### 2.2.4 Entity attribute policy
This defines how access to different fields of entities (table fields) to be controlled.

<img width="642" alt="image" src="https://github.com/user-attachments/assets/32a3c481-4e6d-4ff6-a217-92f046f4b0d2" />

You may define the rule field by field for View, Modify or no-view to the role.

If you want to hide any fields, you select the "check box" individually instead of "All attributes(*)". The field you will not select will be hidden from the role.



## 2.3 Codification of roles
The resource roles name is a text field, therefore the system will accept any type of name you may consider. However, in order to organize it properly, we would recommend the following coding principle:


| Segment Seq.| Digits | Name                | Description                                                |
|-------------|--------|---------------------|------------------------------------------------------------|
| 1           | 2      | Application module  | Enter the module code in 2 digits                          |
| 2           | 2      | Role code           | 2 digits main role code. Use "-" between segments 1 and 2   |
| 3           | 1      | CRUD privilage.     | CRUD action indicator in 1 digit                           |


Example

<img width="1066" alt="image" src="https://github.com/inteacc/hrishelp/assets/96451852/8e65a0ac-4d32-4a2d-b019-c2eec112b288">


### 1. Segment 1: Application module codes

| Module code  | Module name                                         |
|--------------|-----------------------------------------------------|
| 01           | Master data General                                 |
| 02           | Organization and compensation management            |
| 03           | Hiring management                                   |
| 04           | Talents and succession planning                     |
| 05           | Performance management                              |
| 07           | Leave and attendance                                |
| 08           | Payroll                                             |
| 09           | Loan management                                     |
| 08           | Income tax                                          |
| 09           | Employee fund                                       |


### 2.2 Segment 2 - Role code

Role codes will have 3 different categories for which the serial starts as defined below:


Start with 001 and increment by 1

| Category name   | Sequence                                                                                         |
|-----------------|-------------------------------------------------------------------------------------------------|
| Master data     | Start with 11. <br/> Each role code will have 0 for all CRUD and part of CRUD as defined in section 3 below |
| Transactions    | Start with 41
| Business roles or parent role | 91        |                                                                           |

Role creation recorded training session.

https://us06web.zoom.us/rec/share/D1TQx_XlPYAdG5cqC6sPY88Xvd0p3_MENZsUWAbcIdn395SbEaohDcQJxyitiG01.7DnvxXzfXIipUrkm


### 2.3 Segment 3 - CRUD privilage

| Value | Meaning                                                                                         |
|-------|-------------------------------------------------------------------------------------------------|
| 0     | When the role is defined with all the access privileges i.e. CRUD - Create, Read, Update, Delete. |
| 1     | Create privilege only                                                                           |
| 2     | Read only                                                                                       |
| 3     | Update only                                                                                     |
| 4     | Delete only                                                                                     |
| 5     | Create, Read, Update (no delete)                                                                |
| 6     | Read entity and attributes only (no menu access)                                                |

## 2.4 Row level role

Row-level roles allow you to restrict access to particular rows of data, in other words to entity instances.


<img width="1736" alt="image" src="https://github.com/user-attachments/assets/d6d158e7-5f69-4261-a037-1dd3b3be3c19" />

For example, when you use criteria Company code "RTM" and apply to any role, the user of the role will have access to only the company code defined.

After you write the rule, click on the Check button to ensure, the syntax is correct.


## 2.5 User substitution

User substitution option can be used when you want to substitute an user during his/her vacation for example. 

<img width="1231" alt="image" src="https://github.com/user-attachments/assets/0f6b422b-fc03-44a1-af42-325a41208747" />


<img width="1390" alt="image" src="https://github.com/user-attachments/assets/db4c5c8c-a52a-4ff0-9eef-73bcf698155d" />

As you may have noticed that there is start and end date to specify the effective date. 
 

# 3.0 Background job
You can schedule a background job to run a program to update the approval status of different documents e.g. When the workflow is fully approved/declined, the approval status of the original document e.g. Leave application, hiring request etc. to be updated automatically.

In order to automatically update the approval status, you have two alternative options:
1) Quartz job in Inteacc
2) Schedule job in the database

### 3.1 Quartz job
In your Inteacc HCM system there is a built-in functionality to schedule specific job to be executed automatically based on the frequency scheduled.

In quartz job you can:

* Create new Quartz jobs from the existing implementation of org.quartz.Job interface.
* Pause and resume jobs execution.
* Trigger immediate execution of inactive jobs.
* Edit job triggers and parameters.
* Delete jobs.

<img width="1788" alt="image" src="https://github.com/user-attachments/assets/6a952c4e-779c-4f4f-9b12-c3291a83f615">


## 3.2. Schedule the job in the database
Follow the documentation of respective database.


# 4 - Configuration and master data

## 4.1 Master data: create 
Create the master data according to the following sequence

### General master data
1. Business Industries
1. Continents
1. Currency
1. Country and provinces
1. Holiday
1. Holiday Calendar
1. Punctual attend criteria
1. OT rounding rules
1. Workshift
1. Workshift rotate rules
1. Operating location
1. Unit of measure
1. Religion
1. District
1. Hierarchy Group
1. Hierarchies
1. Company


### Accounts
1. Account Group
1. Account
1. Bank Category
1. Bank
1. Bank branch
1. Bank account
1. Cash account
1. Cost centre category
1. Cost centre group
1. Cost centre
1. Financial year

### Tax
1. Tax authority
1. Tax profile


### Organization
1. Job family
1. Functional area
1. Department
1. Section
1. Employee group
1. Empl grades
1. Empl category
1. Designation

### Leave & attendance
1. Leave type
1. Late penalties
1. Leave year
1. Leave profile


### Payroll
1. Calc methods
1. Income year
1. Allowance
1. Payroll rules
1. Payscale structure
1. Payscale
1. OT rounding rules
1. Control account Prs

### Employee funds
1. Employee fund profile
1. Financial year
1. Fund rules




