Release notes

# Release 26.02.211

## Perquisite
1 - New Option to maintain perquisite master data, perquisite to specific employees. This is covered in [Compensation module](https://github.com/inteacc/hrishelp/wiki/Employee-Compensation-management#25-perquisite)

2 - Perquisite in Income tax as explained in the [income tax module](https://github.com/inteacc/hrishelp/wiki/Income-tax-Bangladesh#23-perquisite-income)


# Release 26.02.031

## 🔹 Loan Module – Enhancement Summary (User View)
### 1. 📂 Loan Document Management (New)

* Users can now upload and manage documents at the loan account level.
* System supports multiple document types (e.g., agreement, approval letter, settlement docs).
* Each document can be validated/marked as verified, improving audit and compliance tracking.
* Post-disbursement documents can be mandatory, based on loan type configuration.
* A lead time (in days) can be defined for uploading required post-disbursement documents.

Benefit:
✔ Better compliance
✔ Clear visibility of pending / validated documents
✔ Reduced manual follow-up

### 2. 🧾 Loan Receipt Tracking

* Introduction of Loan Account Receipt tracking.
* Enables recording and linking of repayment or adjustment receipts directly with loan accounts.

Benefit:
✔ Improved repayment traceability
✔ Better reconciliation support

### 3. 📊 Enhanced Loan Type Configuration

* New controls added at Loan Type level:
* Approval Status Control
* Loan types can now enforce approval states more strictly.
* Installment Deduction Date Rule
* Clear rules on when installment deduction should start.
* Post-Disbursement Document Rules
* Configure whether documents are mandatory after disbursement.
* Define allowed upload time window (lead time).

Benefit:
✔ More flexible loan policy setup
✔ Reduced exceptions and manual overrides

### 4. 🔀 Loan Account Merging

* A loan account can now be merged with another loan account.
* System maintains reference to the merged loan account ID.

Use case:

* Loan restructuring
* Loan consolidation
* Correction of duplicate accounts

Benefit:
✔ Cleaner loan history
✔ Better lifecycle management

### 5. ⚠️ Special Approval & Override Handling

* Support for special allowance / approval levels on loan accounts.
* Ability to override system rules, with proper flagging and comments.
* Mandatory comments for overrides or special cases.

Benefit:
✔ Controlled flexibility
✔ Better audit trail for exceptions

### 6. ✍️ Write-Off Management

* Loan accounts now support write-off amount tracking.
* Enables partial or full write-off scenarios to be formally recorded.

Benefit:
✔ Accurate financial reporting
✔ Clear loan closure handling

### 7. 🗓️ Early Settlement Application Enhancements

* Early settlement applications now capture:
* Application date
* Reason for early settlement

Benefit:
✔ Better justification and approval tracking
✔ Improved reporting



# Release 26.1.275

<img width="556" alt="image" src="https://github.com/user-attachments/assets/38058cf4-865c-461a-9888-7f94a63ac5ee" />


# Release 26.1.18

The top panel of the main view has been enhanced:
<img width="544" alt="image" src="https://github.com/user-attachments/assets/c981bb64-0b66-4acf-9cfe-5daac1bc3aa5" />

<img width="274" alt="image" src="https://github.com/user-attachments/assets/8f46b49a-5a81-4e19-8425-c1c1559556cd" />


# Release 26.1.17

| # | Module | Type (Feature / Bug Fix / Enhancement / Tech) | Title | Summary (1–2 lines) | Breaking Change (Yes/No) | How to Update Data | Notes |
|---:|---|---|---|---|---|---|---|
| 1 | Loan | Feature | Change of loan interest | Allows updating loan interest rate for active loans with automatic recalculation of remaining installments. | No | N/A | Applies only to unpaid installments |


# Release 26.1.16

| # | Module | Type (Feature / Bug Fix / Enhancement / Tech) | Title | Summary (1–2 lines) | Breaking Change (Yes/No) | How to Update Data | Notes |
|---:|---|---|---|---|---|---|---|
| 1 | Loan | Feature | Introduce approval status by removing inactive loan type status | Cleaned application of loan type status | No | update the approval status field to approved using SQL | Applies to all loan types |





