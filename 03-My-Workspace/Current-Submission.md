# Interactive Lesson 1.1.4b: Writing Concrete, Single-Purpose Gherkin Scenarios (Remedial Drill)
**Epic:** Epic 1: The QA Mindset and Manual Testing Foundations | **Sprint:** 1.1: Risk and Requirements | **Status:** In Progress

> [!abstract]+ Learning Objectives
> By the end of this remedial drill, you will be able to:
> - Write single-purpose `Scenario:` titles that each verify one specific business rule.
> - Replace vague placeholders with concrete sample values and exact quoted error messages.
> - Align `Given` preconditions, `When` trigger actions, and `Then`/`And` assertions so every seeded record is genuinely tested.
> - Apply consistent domain language (`the HR Admin`, `Employee Directory`) and clean `And` formatting with zero HTML or CSS selectors.

> [!info]+ 1. Concept (10 to 15 mins)
> Good [[Gherkin]] reads like an exact contract that a developer can build and a Playwright test can execute without asking follow-up questions. Here are the 4 discipline rules, shown with a **SauceDemo Login** example:
>
> 1. **One Scenario, One Rule:** Never leave prompt `"or"` lists in a `Scenario:` title or parenthetical notes inside steps.
>    - **Weak:** `Scenario: Blocked user (or missing password) shows an error.`
>    - **Strong:** `Scenario: Locked-out user is blocked from logging in`
> 2. **Concrete Inputs and Exact Quoted Outputs:** Replace vague wording like `"a specific user"` or `"the exact error message"` with real test data and quoted expected text.
>    - **Weak:** `When the shopper enters a blocked username and submits` / `Then the exact error message appears`
>    - **Strong:** `When the shopper logs in with username "locked_out_user" and password "secret_sauce"` / `Then the error banner displays "Epic sadface: Sorry, this user has been locked out."`
> 3. **Every `Given` Record Must Be Tested:** If you seed a second user or an inactive state in `Given`, your `When` and `Then` must actually exercise that record. Also remember to include the submit or save action in `When`.
> 4. **Use `And` and Keep One Persona:** Split multi-part `Given`, `When`, or `Then` conditions onto separate lines starting with `And` instead of joining clauses with `, and`. Keep one consistent third-person persona (`the HR Admin`) and domain name (`Employee Directory`) across the entire `Feature`.

> [!example]+ 2. Step-by-Step Walkthrough (15 mins)
> Use your own Lesson 1.1.3 notes before writing a single line of Gherkin:
> - [ ] Step 1: Open `03-My-Workspace/Test-Cases/Lesson-1.1.3-HR-Directory-User-Story-Ambiguities.md` and review your 3 Pre-Dev Business Rules (case-insensitive duplicate Work Email error, `>= 2` character partial search, and `Status = Inactive` soft delete).
> - [ ] Step 2: Pick concrete employee records for each scenario (full names, work emails, and any required fields). Check that each record seeded in `Given` actually matters to the `When` step.
> - [ ] Step 3: Draft your 3 scenarios using `Given`, `When`, `Then`, and `And`. Check that every `When` includes an explicit submit or search action, and every `Then` asserts exact observable outcomes (including what must NOT appear).
> - [ ] Step 4: Read every line out loud. Delete any leftover `"or"` prompt phrasing, parenthetical hints, extra spaces, trailing periods on `Scenario:` titles, or mentions of `Web Tables page` / `I`.

> [!todo]+ 3. Hands-On Task (30 to 40 mins)
> Rewrite **3 clean, portfolio-ready [[Gherkin]] scenarios** under one `Feature: HR Employee Directory Management` block inside **My Task Answers**:
>
> 1. **Scenario 1 (Happy Path, Add New Employee):** Use concrete values for a new employee (for example, First Name, Last Name, Work Email, and optional fields if you include them). Include an explicit submit action in `When`, and use `Then` + `And` to confirm the employee is saved and appears in the `Employee Directory`.
> 2. **Scenario 2 (Negative Validation, Case-Insensitive Duplicate Work Email):** Seed one concrete existing employee and email in `Given`, open the Add Employee form using `And`, submit a new employee using a different-case version of that exact email in `When`, and assert with `Then` + `And` that the duplicate record is not saved and displays the exact inline error `"An employee with this email address already exists."`.
> 3. **Scenario 3 (Focused Search or Soft-Delete Edge Case, pick ONE):**
>    - **Option A (Soft-Delete Hides Inactive Employee):** Seed an active employee and a soft-deleted (`Inactive`) employee whose name or email you actually search for in `When`, and assert that the inactive employee is excluded (or the zero-result empty state appears if no active employee matches).
>    - **Option B (Case-Insensitive Partial Search Excludes Non-Matches):** Seed at least two active employees with distinct names, search a lowercase partial keyword (`>= 2` characters), and assert with `Then` + `And` that the matching employee appears and the non-matching employee is not shown.
>    - *(Optional Bonus Scenario 4: Zero-result search empty state, or rehiring a soft-deleted Work Email.)*
>
> **Pre-Submit Checklist:**
> - [ ] One clear rule per `Scenario:` title (zero `"or"` option lists, zero trailing periods).
> - [ ] Concrete sample values and the exact quoted duplicate-email error message.
> - [ ] Explicit submit or search trigger in every `When`.
> - [ ] Separate `And` lines used instead of `, and` chains.
> - [ ] Consistent `the HR Admin` persona and `Employee Directory` wording (zero `I`, zero `Web Tables page`, zero HTML/CSS selectors).
> - [ ] Proofread for spelling, spacing, and lowercase text after Gherkin keywords (`Given an...`, `When the...`, `Then the...`).

### My Task Answers
*(Write your Feature and 3 clean Gherkin scenarios below)*
```gherkin

```

> [!question]+ 4. Quick Check (Interview Prep)
> *(Lesson 1.1.4 Q1 and Q2 already passed and are saved in `06-Interview-Prep/Question-Bank.md`.)*
> **Q1:** *"A junior teammate writes: `Given an existing user is in the system, When I sign up with the same email, Then an error appears.` What 2 concrete flaws make this Gherkin scenario weak for developers and QA, and how would you ask them to tighten it?"*

### My Quick Check Answers
- **A1:** 
