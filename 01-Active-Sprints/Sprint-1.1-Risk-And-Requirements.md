---
epic: 1
sprint: 1.1
status: in-progress
---

# Sprint 1.1: Risk and Requirements

**Goal:** Build the foundational [[QA Mindset]]. Understand how quality is prevented vs. detected, how testing fits into software delivery, how to read requirements critically, and how to write clear [[Acceptance Criteria]] using [[Gherkin]].

## Sprint Progress
- [x] **Lesson 1.1.1:** [[Quality Assurance (QA)]] vs. [[Quality Control (QC)]] and [[Risk-Based Testing]]
- [x] **Lesson 1.1.2:** [[SDLC]] vs. [[STLC]] and [[Shift-Left Testing]]
- [ ] **Lesson 1.1.3:** Reading [[User Story|User Stories]] and Spotting Ambiguity
- [ ] **Lesson 1.1.4:** Writing [[Gherkin]] ([[Given-When-Then]]) [[Acceptance Criteria]]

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

### Senior Engineer Review
*(Pending your submission!)*
