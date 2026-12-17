# Lesson 1.1.3 Artifact: HR Directory User Story Ambiguities and Pre-Dev Rules

**Target Model:** https://demoqa.com/webtables  
**Sprint:** [[Sprint-1.1-Risk-And-Requirements]]  
**Concepts:** [[User Story]], [[Shift-Left Testing]], [[Risk-Based Testing]]

---

## User Story Under Review
> *"As an HR Admin, I want to add new employees to the directory and search for them by keyword, so that I can quickly find and manage staff records."*

---

## 1. Identified Ambiguities (4 QA Lenses)

1. **Name Character Rules (Inputs and Boundaries)**
   - **Gap:** The story does not define which characters (letters, digits, spaces, hyphens, or apostrophes) are allowed in the `First Name` and `Last Name` fields.
   - **Question:** Should `First Name` and `Last Name` block digits (`0-9`) and symbols like `@#$%` while allowing hyphens (`-`), apostrophes (`'`), and spaces, and what inline error message should appear if invalid characters are entered?
   - **Risk (Medium):** Medium likelihood an HR Admin mistypes a name, and medium impact because typos delay future searches when finding staff records quickly is required.

2. **Record Management Scope (System and Persistence)**
   - **Gap:** The story uses the vague phrase "manage staff records" without specifying whether editing or deleting existing employees is included in scope, or how deletion should behave.
   - **Question:** Should managing staff records include edit and delete options in this current or a future story (and if delete is included, should it require a confirmation dialog)?
   - **Risk (Medium-High):** Medium likelihood the developer skips adding an edit feature when the HR Admin expected it, and medium-high impact because an HR manager could enter incorrect employee details into the database with no way to fix that record.

3. **Mandatory Fields and Error Feedback (Required vs. Optional)**
   - **Gap:** The story does not define which form fields (`First Name`, `Last Name`, `Email`, `Age`, `Salary`, `Department`) are required versus optional for a valid entry, or how missing fields should be communicated.
   - **Question:** Which fields should be required versus optional for an entry to be valid (for example, `First Name`, `Last Name`, and `Email` mandatory while `Age`, `Salary`, and `Department` are optional), and should missing required fields be marked with `*` and display inline red error text such as `"This field is required"`?
   - **Risk (High):** Medium-high likelihood an HR Admin rushes through a form without knowing what is optional and what is not, and high impact if forcing optional fields blocks adding new hires or missing required fields leaves HR unable to reach an employee via email.

4. **Duplicate Entries and Keyword Search Behavior (Error and Edge States)**
   - **Gap:** The story does not define how the system handles duplicate employee records or zero-result keyword searches, nor which fields the search bar queries.
   - **Question:** Should the system block duplicate entries based on a unique Work Email address, and should the keyword search perform a case-insensitive partial match across `First Name`, `Last Name`, `Email`, and `Department` (plus what message appears when zero results match)?
   - **Risk (High):** High likelihood an HR Admin searches using a partial name or department or accidentally re-adds an existing staff member, and high impact because overly strict exact-match searching leads to false "not found" results, causing duplicate records and corrupted directory data.

---

## 2. Concrete Pre-Dev Business Rules

1. **Duplicate Record Prevention:** The system must treat Work Email as a unique identifier (case-insensitive). If an HR Admin submits a new employee with an email address that already exists in the directory, the system must block the save and display the inline error: `"An employee with this email address already exists."`
2. **Search Behavior and Matching:** The keyword search bar must execute a case-insensitive, partial-match (`CONTAINS`) query across `First Name`, `Last Name`, `Email`, and `Department` after at least 2 characters are typed, returning active employees sorted alphabetically by `Last Name` (A-Z). *(Senior QA Follow-up: Confirm leading/trailing spaces are trimmed before counting 2 characters and define the empty-state message.)*
3. **Soft-Delete Data Protection:** Deleting or removing an employee from the directory must perform a soft delete (`Status = Inactive`) rather than permanently purging the database record, hiding the employee from standard search results while preserving historical audit trails. *(Senior QA Follow-up: Define rehire behavior if a soft-deleted email is submitted again under Rule 1.)*
