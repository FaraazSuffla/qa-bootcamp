---
epic: 1
sprint: 1.1
status: completed
---

# Sprint 1.1: Risk and Requirements

**Goal:** Build the foundational [[QA Mindset]]. Understand how quality is prevented vs. detected, how testing fits into software delivery, how to read requirements critically, and how to write clear [[Acceptance Criteria]] using [[Gherkin]].

## Sprint Progress
- [x] **Lesson 1.1.1:** [[Quality Assurance (QA)]] vs. [[Quality Control (QC)]] and [[Risk-Based Testing]]
- [x] **Lesson 1.1.2:** [[SDLC]] vs. [[STLC]] and [[Shift-Left Testing]]
- [x] **Lesson 1.1.3:** Reading [[User Story|User Stories]] and Spotting Ambiguity
- [x] **Lesson 1.1.4:** Writing [[Gherkin]] ([[Given-When-Then]]) [[Acceptance Criteria]]
  - [x] **Remedial Drill 1.1.4b:** Rewriting Concrete, Single-Purpose [[Gherkin]] Scenarios (HR Employee Directory)

---

## Lesson 1.1.1: QA vs. QC and Thinking in Risk

### 1. Concept
In everyday conversation, people use "QA" and "testing" as if they mean the exact same thing. In a real engineering team, there is an important distinction:

- **[[Quality Assurance (QA)]] (Process and Prevention):** QA is about *preventing* defects before code is even written. It focuses on improving how the team builds software (clear requirements, code reviews, coding standards, automated safety nets) and asking *"What could go wrong?"* during planning.
  - *Real-world example:* Before developers build a checkout page for an e-commerce app, a QA engineer reviews the design and asks: *"What happens if a user's card expires, or if they double-click 'Pay Now' on slow Wi-Fi?"* Fixing that requirement upfront prevents a double-charge bug from ever existing.
- **[[Quality Control (QC)]] (Product and Detection):** QC is about *finding* defects in the finished (or partially finished) product. Running manual test cases, inspecting screens, and executing automated checks against an app are QC activities.
  - *Real-world example:* Opening the staging checkout page, entering an expired test card, clicking "Pay Now" twice, and verifying only one error appears and no duplicate order is created.

Why does this matter? Because **you can never test everything**. Every feature has infinite combinations of inputs, devices, networks, and user behaviors. That is why great QA engineers use **[[Risk-Based Testing]]**: prioritizing testing effort based on:
$$\text{Risk} = \text{Likelihood of Failure} \times \text{Business Impact}$$
A typo on a rarely visited "About Us" page is low risk. A broken discount code or payment timeout on checkout is high risk.

---

### 2. Walkthrough (Chrome DevTools + DemoQA)
Let's inspect a real web form with a QA mindset using free browser tools (no code required yet).

1. Open **Google Chrome** and go to [DemoQA Text Box](https://demoqa.com/text-box).
2. Press `F12` (or right-click anywhere on the page and click **Inspect**) to open **Chrome DevTools**.
3. Click the **Elements** tab (top-left of DevTools), or click the element picker icon (`Ctrl+Shift+C`) and click on the **Email** input field.
   - Notice its HTML `<input>` attributes (like `placeholder`, `type="email"`, `id="userEmail"`).
4. Now look at the whole form as a **QA Engineer** (not just a user):
   - Fields present: **Full Name**, **Email**, **Current Address**, **Permanent Address**, and a **Submit** button.
   - Try typing `not-an-email` into **Email** and clicking **Submit**.
   - Look at what happens visually (red border? error message? nothing?) and check whether the output box appears below the button.
5. Next, try submitting the form completely empty, and then try entering a very long string or spaces (`   `) in **Full Name**.
   - Notice the difference between **QC** (*"Did the Email field reject `not-an-email`?"*) and **QA** (*"Wait, the requirements never defined what makes a 'valid' Full Name, whether fields are required, or what error message the user should see!"*).

---

### 3. Hands-On Task
Open [DemoQA Text Box](https://demoqa.com/text-box) (or [DemoQA Practice Form](https://demoqa.com/automation-practice-form) if you want an extra challenge, though **Text Box** is our focus here) and put on your **QA + Risk** hat.

Submit the following in chat (or add your response below this section in this file and tell me):
1. **QA vs. QC Classification:** List **2 QA (prevention)** questions you would ask *before* a developer builds the DemoQA Text Box form, and **2 QC (detection)** checks you ran *on* the live form.
2. **Risk Assessment:** Imagine this Text Box form is actually a **"Contact Support / Update Billing Profile"** form on a real shopping site. Identify **3 potential risks/failure scenarios** on this form and rate each one as **High**, **Medium**, or **Low Risk** with a 1-sentence justification explaining both *likelihood* and *impact*.
3. **Observed Behavior:** Report at least **1 surprising or unclear behavior** you noticed when testing the Email or Full Name fields on DemoQA Text Box.

---

### 4. Quick Check (Interview Prep)
Answer these two questions in your own words:
1. *"In an interview, someone asks you: 'Isn't QA just finding bugs at the end of a sprint?' How do you explain the difference between QA and QC?"*
2. *"You have only 30 minutes before a release to test a new login and profile-settings update. How do you decide what to test first?"*

---

### Student Submission (Lesson 1.1.1)
- **1. QA vs. QC Classification:**
  - **QA (Prevention) Questions:**
    1. Should there be a limit to the number of characters a user is allowed to enter in the text boxes?
    2. Should the user be allowed to type in text alongside numerical and special characters?
  - **QC (Detection) Checks:**
    1. Did the email field display an error if an incompatible email was entered?
    2. Does the submit button allow submitting blank forms?
- **2. Risk Assessment:**
  1. Empty box below the Submit button that looks similar to a text box yet cannot be clicked or typed into — **Low Risk**: visual/styling issue causing no real harm.
  2. Allowing users to submit blank forms could clutter support tickets — **Medium Risk**: support can skip blank forms and move onto real tickets.
  3. Not specifying the layout/order of address fields or required info in a delivery form — **High Risk**: products could be delayed or sent to wrong locations.
- **3. Observed Behavior:**
  - Able to input numerical characters into the Full Name text box.
- **Quick Check Answers:**
  - **A1:** Finding bugs at the end is QC (product & detection in finished/partially finished software). QA is about process & prevention—preventing defects before code is written.
  - **A2:** Use Risk-Based Testing ($\text{Likelihood} \times \text{Business Impact}$) to prioritize tests from High to Low risk.

### Senior Engineer Review
- **Status:** ✅ **Passed. Ready for Lesson 1.1.2.**
- **What you did well:**
  - Clean separation between **QA (prevention before coding)** and **QC (detection on the live form)**. Your character-limit and allowed-characters questions are exactly what good QAs ask during backlog refinement.
  - Real hands-on observation on DemoQA (`Full Name` accepts numbers, blank forms submit, and the output container styling looks confusing).
  - Clear understanding of QA vs. QC and Risk-Based Testing in both Quick Check answers.
- **Points to sharpen (Coach's Notes):**
  1. **Always include BOTH halves of the risk formula (`Likelihood × Impact`):** Your justifications covered *impact* well, but omitted *likelihood*. For example, blank-form submission has *high likelihood* (accidental Enter/double-clicks or bots) and could become *High Risk* if spam floods support.
  2. **Watch for silent failures and input-validation edge cases:** On DemoQA, invalid email (`not-an-email`) only turns the border red with **no error message** (an accessibility/UX defect), and free-text fields without length/sanitization rules risk UI truncation or script injection.
  3. **Polish wording for real bug reports and interviews:** Catch small typos (`black` → `blank`, `more` → `move`) and swap conversational phrasing (*"believe it or not"*) for direct interview language (*"Actually, finding bugs at the end is Quality Control..."*).

---

## Lesson 1.1.2: SDLC vs. STLC and Shift-Left Testing

### 1. Concept
- **[[SDLC]] (Software Development Life Cycle):** The end-to-end process an engineering team follows to plan, design, build, test, deploy, and maintain software.
- **[[STLC]] (Software Testing Life Cycle):** The structured testing process QA runs *in parallel* with the SDLC: Requirement Analysis → Test Planning → Test Case Design → Test Environment Setup → Test Execution → Test Closure.
- **[[Shift-Left Testing]]:** Moving testing activities earlier ("left" on the project timeline) so defects are prevented in requirements and design rather than caught after coding.

### Student Submission (Lesson 1.1.2)
- **1. STLC Mapping (Phases 1–3):**
  - **Requirement Analysis:**
    1. Define a testable scope
    2. Spot ambiguities
  - **Test Planning:**
    1. Define the test plan
    2. Define the tools
  - **Test Case Design:**
    1. Write test cases and scripts
    2. Prepare test data
- **2. Shift-Left Defect Prevention:**
  1. Ambiguity between required and optional fields. Ask the PM if we can define these so users understand what they need to fill out in order to submit successfully. Catching it early ensures developers include it day 1 instead of fixing it later alongside high-priority bugs.
  2. Date of Birth field allows choosing dates in the future. Tell them to ensure that isn't an option. Catching it early ensures developers include it day 1 instead of fixing it later alongside high-priority bugs.
- **Quick Check Answers:**
  - **A1:** SDLC is the process ("princess" typo) of building and deploying while STLC is a subset focused on testing and quality verification. QA should be involved at every stage of the process.
  - **A2:** Shift-left testing is moving testing earlier in development to catch bugs ("bubs" typo) and ambiguities in the SDLC earlier rather than later, saving time and effort—for example, holding a "Three Amigos" meeting before a sprint to brainstorm checkout discount edge cases (expired codes, case sensitivity, stacked discounts) and write Given-When-Then Acceptance Criteria before coding starts.

### Senior Engineer Review
- **Status:** ✅ **Passed. Ready for Lesson 1.1.3.**
- **What you did well:**
  - **Real defect hunting on DemoQA Practice Form:** You spotted two genuine flaws on the live form: missing visual indicators for required vs. optional fields, and a Date of Birth calendar that lets users select **future dates**.
  - **Clear Shift-Left mindset and Agile awareness:** Your "Three Amigos" example in A2 accurately shows how PO + Dev + QA align on edge cases before coding starts.
- **Points to sharpen (Coach's Notes):**
  1. **Make STLC actions concrete and feature-specific, not textbook labels:** Phrases like *"Define the test plan"* or *"Prepare test data"* apply to any project. For a Student Registration Form, be concrete. For example, **Requirement Analysis:** *"Verify whether Mobile accepts only 10 digits or international `+` prefixes"* / **Test Planning:** *"Prioritize Mobile, Email, and Submit as High Risk across Chrome and Firefox"* / **Test Case Design:** *"Prepare boundary data for 9, 10, and 11-digit mobile inputs and invalid file uploads."*
  2. **Ask collaborative questions instead of dictating solutions:** For Date of Birth, avoid *"I would not have a question... rather just tell them."* Even when a bug seems obvious, ask a question that uncovers hidden business rules: *"Should Date of Birth block future dates, and is there also a minimum age (e.g., 13+ or 16+) for student registration?"*
  3. **Tailor your "Why it saves rework" reasoning and proofread:** Avoid copy-pasting the same rationale across items. Explain the specific rework (e.g., retrofitting datepicker constraints *and* backend DB validation/data cleanup). Also watch small typos before sharing with a team (`princess` → `process`, `bubs` → `bugs`, `manger` → `manager`, `inst` → `isn't`).
  4. **Tighten interview phrasing for A1:** Prefer saying STLC runs **in parallel / alongside** SDLC (rather than calling it a "subset" that sounds like a single late phase), and be ready to explain Shift-Left in 2–3 spoken sentences using your own Student Registration Form example.

---

## Lesson 1.1.3: Reading [[User Story|User Stories]] and Spotting Ambiguity

### 1. Concept
- **[[User Story]]:** A short Agile requirement written from the user's perspective (*"As a [role], I want [goal], so that [value]"*).
- **Spotting Ambiguity:** User stories focus on the *happy path* and often omit boundary limits, required indicators, error states, and permissions. QA probes these gaps *before* coding using 5 lenses: **Inputs and Boundaries**, **Required vs. Optional**, **Error and Edge States**, **Permissions**, and **Persistence/Confirmation**.

### Student Submission (Lesson 1.1.3)
- **1. Spot 4 Ambiguities:**
  1. **Gap:** The story does not define which characters (letters, digits, spaces, hyphens, or apostrophes) are allowed in the First Name and Last Name fields.
     - **Question:** Should First Name and Last Name block digits (0-9) and symbols like @#$% while allowing hyphens (-), apostrophes ('), and spaces, and what inline error message should appear if invalid characters are entered?
     - **Risk (Likelihood × Impact):** Medium Likelihood the HR admin accidentally mistypes the persons name. Medium Impact as searching for the person in future due to accidental added or removed letters causes delays when having to quickly find manage staff records is valuable.
  2. **Gap:** The story uses the vague phrase 'manage staff records' without specifying whether editing or deleting existing employees is included in scope, or how deletion should behave.
     - **Question:** Should managing staff records include edit and delete options in this current or future story?
     - **Risk (Likelihood × Impact):** Medium-High Risk: Medium likelihood that the developer skips adding an edit feature when the HR Admin expected it, and medium-high impact because an HR manager could enter incorrect employee details into the database with no way to fix that record.
  3. **Gap:** (Accidental paste of Question) Which fields should be required versus optional for an entry to be valid (for example, First Name, Last Name, and Email mandatory while Age, Salary, and Department are optional), and should missing required fields be marked with * and display inline red error text such as "This field is required"?
     - **Question:** which fields will be required vs optional in order for a entry to be valid, and what type of error should we display if the HR admin misses required information?
     - **Risk (Likelihood × Impact):** Medium-High likelihood HR admin rushes through a form without knowing whats optional and what is not. High impact that someone does not get added to the directory due to forcing optional fields or being unable to contact the person due to required fields missing such as phone number or email address.
  4. **Gap:** The story does not define how the system handles duplicate employee records or zero-result keyword searches, nor which fields the search bar actually queries.
     - **Question:** Should the system block duplicate entries based on a unique Work Email address, and should the keyword search perform a case-insensitive partial match across First Name, Last Name, Email, and Department?
     - **Risk (Likelihood × Impact):** High likelihood that an HR Admin searches using a partial name or department or accidentally re-adds an existing staff member and high impact because overly strict exact-match searching leads to false "not found" results, causing duplicate records and corrupted directory data.
- **2. Concrete Pre-Dev Business Rules:**
  1. Duplicate Record Prevention: The system must treat Work Email as a unique identifier (case-insensitive). If an HR Admin submits a new employee with an email address that already exists in the directory, the system must block the save and display the inline error: "An employee with this email address already exists."
  2. Search Behavior and Matching: The keyword search bar must execute a case-insensitive, partial-match (CONTAINS) query across First Name, Last Name, Email, and Department after at least 2 characters are typed, returning active employees sorted alphabetically by Last Name (A-Z).
  3. Soft-Delete Data Protection: Deleting or removing an employee from the directory must perform a soft delete (Status = Inactive) rather than permanently purging the database record, hiding the employee from standard search results while preserving historical audit trails.
- **Quick Check Answers:**
  - **A1:**
    1. File Constraints and Validation: "What file formats (e.g., JPG, PNG, WebP) and maximum file size (e.g., 5MB) are allowed, and what error message should appear if a user uploads an unsupported file?"
    2. Image Processing and Display: "Will the system automatically crop, resize, or compress the image into a square/circle avatar, or do we need a cropping tool in the UI?"
    3. Lifecycle and Security: "Can users replace or delete an existing profile picture, and are uploaded images scanned for malicious content or inappropriate media?"
  - **A2:**
    - Difference: A happy path is the ideal, standard scenario where everything works as expected without errors (e.g., an HR Admin enters valid employee details and clicks save). An edge case is an unusual, boundary, or unexpected scenario at the extremes of normal usage (e.g., entering a hyphenated name with 100 characters, submitting a duplicate email, or losing internet connection mid-save).
    - Why Developers Miss Edge Cases: Developers naturally focus on building the core functional logic first ("making it work"). Under tight sprint deadlines, if edge cases are not explicitly written in the Acceptance Criteria, developers either assume they are out of scope or overlook rare user behaviors and data anomalies.

### Senior Engineer Review
- **Status:** ✅ **Passed. Ready for Lesson 1.1.4.**
- **What you did well:**
  - **Full 5-Lens Coverage:** Your 4 ambiguities span Inputs/Boundaries, Scope/Persistence, Required vs. Optional, and Search/Duplicate Edge States rather than repeating the same angle.
  - **Strong, testable Pre-Dev Business Rules:** Rules 1, 2, and 3 define concrete boundaries (`>= 2` characters, A-Z sorting, case-insensitive Work Email uniqueness, exact inline error text, and `Status = Inactive` soft delete). Any developer or tester can verify those rules immediately.
  - **Sharp interview answers:** Your profile-picture clarifying questions cover formats, size limits, cropping, replacement, and security scanning, and your Happy Path vs. Edge Case distinction uses concrete examples.
- **Points to sharpen (Coach's Notes):**
  1. **Check every field against the real UI:** In Item 3's Risk, you referenced `phone number`, which does not exist on the DemoQA Web Tables form (`First Name`, `Last Name`, `Email`, `Age`, `Salary`, `Department` only). Always verify field names against the actual screen or wireframe before sharing notes.
  2. **Keep Gaps and Questions aligned and watch paste-overs:** In Item 3, you accidentally pasted the revised Question into the `Gap` slot and left the unedited question below it. In Item 2 and Item 4, your `Gap` mentioned deletion behavior and zero-result searches, yet your `Question` left both out. Every issue raised in a Gap should have a matching question with concrete options.
  3. **Spot cross-rule edge cases:** Look at how your own Rules 1 and 3 interact. If Rule 3 soft-deletes an employee (`Status = Inactive`) and Rule 1 blocks duplicate Work Emails across the directory, what happens when a former employee is **rehired** with the same Work Email? Also test what Rule 2 does when an HR Admin types leading spaces (`"   "`) before the 2-character threshold.
  4. **Proofread before submitting:** Catch leftover copy-paste fragments (`and Last Name and Last Name`, `4. -`, `whats`, `persons`, `a entry`).

---

## Lesson 1.1.4: Writing [[Gherkin]] ([[Given-When-Then]]) [[Acceptance Criteria]]

### 1. Concept
- **[[Acceptance Criteria]]:** The specific, testable conditions a User Story must satisfy before the Product Owner marks it Done.
- **[[Gherkin]]:** A structured plain-English syntax (`Feature`, `Scenario`, `Given`, `When`, `Then`, `And`) used to write clear Acceptance Criteria that double as living documentation and automated test specs.
- **[[Given-When-Then]]:** `Given` sets the precondition, `When` describes the user or system action, and `Then` asserts the observable outcome. Keep steps focused on *behavior*, not fragile UI selectors.

### Raw Student Submission (Lesson 1.1.4, Attempt 1)
```gherkin
Feature: HR Employee Directory Management

  Scenario: Successfully adding a valid new employee to the directory.
    Given that the HR admin has opened the add employee form
    When they have entered valid required and or optional infomation
    Then the new employee is saved and appears in the directory

  Scenario: Blocking a duplicate Work Email (or missing required field) with an exact inline error message.
    Given  An existing employee with a specific Work Email is already in directory, and the HR Admin opens the Add Employee form.
    When They enter a new employee using that same email (even with different uppercase/lowercase letters if you want to test case-insensitivity) and submit.
    Then The duplicate record is not saved, and the exact inline error message appears.

  Scenario: Case-insensitive partial keyword search, zero-result empty state, or soft-delete hiding an inactive employee from search results
    Given I am on the Web Tables page with active employee "Cierra Vega" ("cierra@example.com") and deleted employee "Alden Cantrell" ("alden@example.com")
    When I enter "cie" into the search box
    Then I should see "Cierra Vega" in the results table
```
- **A1:**  Gherkin is a business specification, not an automation script. Focusing on user behavior keeps tests readable for non-technical stakeholders and prevents them from breaking every time a developer updates a CSS class or HTML ID.
- **A2:** Given-When-Then acts as a shared contract before coding begins. Developers get clear boundaries on what to build, QA gets an exact test blueprint, and both know the story is "done" the moment all Then outcomes pass.

### Senior Engineer Review (Attempt 1)
- **Status:** Revision Required (Score: **62 / 100**, below the 80% mastery threshold). Quick Check Q1 and Q2 passed and are logged in `06-Interview-Prep/Question-Bank.md`.
- **Rubric Breakdown:**
  1. Technical correctness (35%): **20 / 35**
  2. Test coverage and edge cases (25%): **13 / 25**
  3. Reasoning and explanations (20%): **19 / 20**
  4. Code quality and presentation (10%): **4 / 10**
  5. Independence (10%): **6 / 10**
- **What You Did Well:**
  - Both Quick Check answers (A1 and A2) are sharp, accurate, and interview-ready.
  - Zero HTML tags, CSS classes, or element IDs leaked into the scenarios.
  - Scenario 3 switched to concrete names and inputs (`"Cierra Vega"`, `"cierra@example.com"`, `"cie"`), which is the right direction.
- **Exact Mistakes and Hints (Fix in Remedial Drill 1.1.4b):**
  1. **Vague placeholders instead of concrete test data (Scenarios 1 and 2):** Phrases like `"valid required and or optional infomation"`, `"a specific Work Email"`, and `"the exact inline error message"` force developers and testers to guess. *Hint:* Pull real values directly from your Lesson 1.1.3 rules (a concrete name and email, plus the exact error string `"An employee with this email address already exists."` in quotes).
  2. **Missing trigger action in Scenario 1:** `When they have entered...` never submits the form. *Hint:* Add the save or submit step using `And`.
  3. **Prompt text and meta-instructions pasted into Gherkin (Scenarios 2 and 3):** Titles still list multiple `"or"` options copied from the prompt, and Scenario 2's `When` still contains `(even with different uppercase/lowercase letters if you want to test case-insensitivity)`. *Hint:* Give each scenario one specific title for the single rule it tests, and pick one concrete input (for example, submitting `"CIERRA@example.com"` when `"cierra@example.com"` exists) instead of describing the option in parentheses.
  4. **Unused `Given` setup and untested soft-delete claim (Scenario 3):** You set up deleted employee `"Alden Cantrell"`, then searched `"cie"`. Even if `"Alden Cantrell"` were active, `"cie"` would never match him, so the test does not prove soft-deleted records are hidden. Also, `Then I should see "Cierra Vega"` does not check that non-matching rows are excluded. *Hint:* Make your `Given` setup match what `When` actually queries, and assert both what appears and what must not appear using `And`.
  5. **Gherkin formatting and consistent domain voice:** Split multi-part `Given` and `Then` lines with the `And` keyword instead of `, and`. Keep one consistent persona (`the HR Admin`) and domain name (`Employee Directory`) across all 3 scenarios instead of switching to `I` and `Web Tables page`.
- **Proofreading Fixes Noted:** `infomation` should be `information`; `in directory` should be `in the directory`; remove the extra space in `Given  An`; keep lowercase after keywords (`Given an...`, `When the...`, `Then the...`) and avoid trailing periods on `Scenario:` titles.
- **Next Step:** Complete **Remedial Drill 1.1.4b** in `03-My-Workspace/Current-Submission.md`. Once it passes at 80% or higher, we will archive your clean Gherkin file to `03-My-Workspace/Test-Cases/`, build your Sprint 1.1 cheat sheet in `07-Resources/`, and mark Sprint 1.1 complete.

### Raw Student Submission (Remedial Drill 1.1.4b)
```gherkin
Feature: HR Employee Directory Management

  Scenario: HR Admin adds a new active employee with required and optional details
    Given the HR Admin is on the Employee Directory page
    And the HR Admin opens the Add Employee form
    When the HR Admin enters First Name "Nadia", Last Name "Kowalski", Work Email "nadia.kowalski@company.com", and Department "Engineering"
    And the HR Admin submits the Add Employee form
    Then the new employee record is saved
    And "Nadia Kowalski" with Work Email "nadia.kowalski@company.com" and Department "Engineering" appears in the Employee Directory

  Scenario: Duplicate work email is rejected regardless of letter case
    Given an active employee "David Chen" exists with Work Email "david.chen@company.com"
    And the HR Admin opens the Add Employee form
    When the HR Admin enters First Name "David", Last Name "Chen", and Work Email "DAVID.CHEN@company.com"
    And the HR Admin submits the Add Employee form
    Then the duplicate employee record is not saved
    And the inline error message "An employee with this email address already exists." is displayed

  Scenario: Soft-deleted inactive employee is excluded from partial keyword search results
    Given an active employee "Tariq Hassan" exists with Work Email "tariq.hassan@company.com"
    And a soft-deleted employee "Tariq Patel" exists with Status "Inactive" and Work Email "tariq.patel@company.com"
    And the HR Admin is on the Employee Directory page
    When the HR Admin searches for "ta" in the Employee Directory search bar
    Then "Tariq Hassan" appears in the Employee Directory
    And "Tariq Patel" does not appear in the Employee Directory

```
- **A1:** First, vague placeholders like "an existing user", "the same email", and "an error appears" leave developers guessing exact validation rules (like case sensitivity) and UI text—I would ask them to use concrete sample values (e.g., "david.chen@company.com") and quote the exact expected error message. Second, "sign up" blurs data entry with the submit action and fails to confirm the duplicate was blocked, so I would ask them to use a consistent third-person persona, add an explicit submit step with And, and assert both that the record is not saved and that the error displays.

### Senior Engineer Review (Remedial Drill 1.1.4b)
- **Status:** Passed (**96 / 100**). Lesson 1.1.4 and **Sprint 1.1** are complete.
- **Rubric Breakdown:**
  1. Technical correctness (35%): **34 / 35**
  2. Test coverage and edge cases (25%): **23 / 25**
  3. Reasoning and explanations (20%): **20 / 20**
  4. Code quality and presentation (10%): **10 / 10**
  5. Independence (10%): **9 / 10**
- **What You Did Well:**
  - Every single gap from Attempt 1 was resolved cleanly: single-purpose titles, concrete names and emails, exact quoted error string (`"An employee with this email address already exists."`), explicit submit actions with `And`, and consistent `the HR Admin` / `Employee Directory` language.
  - Scenario 3's test data design is sharp: pairing active `"Tariq Hassan"` with soft-deleted `"Tariq Patel"` and searching `"ta"` verifies case-insensitivity, the 2-character threshold, and soft-delete exclusion in one focused check with zero unused setup.
  - Quick Check A1 accurately spots both specification flaws and gives practical, collaborative review feedback.
- **Senior QA Nuances to Keep in Mind:**
  1. **Isolate the unique constraint in Scenario 2:** Because both the existing employee and the submitted form use `"David"` `"Chen"`, a buggy backend that deduplicates on full name instead of email could still pass the test. Using a different name (for example, `"Daniel"` `"Brooks"`) with `"DAVID.CHEN@company.com"` proves the rejection is triggered strictly by Work Email.
  2. **Queue remaining edge cases for Milestone 1 and Epic 4:** Keep zero-result empty states (`"No rows found"`) and rehiring a soft-deleted Work Email on your test backlog when building full test suites.
- **Proofreading Fixes:** Zero typos in the Gherkin scenarios. Replaced one em-dash (`text—I`) with a period when archiving Quick Check A1 into `06-Interview-Prep/Question-Bank.md`.
- **Sprint 1.1 Artifacts Archived:** Saved clean Gherkin specs to `03-My-Workspace/Test-Cases/Lesson-1.1.4-HR-Directory-Gherkin-Acceptance-Criteria.md` and generated the Sprint 1.1 reference guide in `07-Resources/Sprint-1.1-Risk-Requirements-And-Gherkin-Cheat-Sheet.md`.
