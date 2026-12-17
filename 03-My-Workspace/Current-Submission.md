# Interactive Lesson 1.1.4: Writing Gherkin (Given-When-Then) Acceptance Criteria
**Epic:** Epic 1: The QA Mindset and Manual Testing Foundations | **Sprint:** 1.1: Risk and Requirements | **Status:** In Progress

> [!info]+ 1. Concept (15 to 20 mins)
> Once your team resolves ambiguities in a [[User Story]], you lock those decisions into **[[Acceptance Criteria]]**: the exact conditions a feature must pass before it can be marked Done.
>
> One of the cleanest ways to write Acceptance Criteria is **[[Gherkin]]**, a structured plain-English format built around **[[Given-When-Then]]**:
> - **Feature:** The capability being built (for example, `Employee Directory Management`).
> - **Scenario:** One specific rule or behavior to verify (happy path, negative validation, or edge case).
> - **Given:** The starting state or precondition *before* the user acts (for example, `Given an HR Admin is on the Employee Directory page`).
> - **When:** The action the user or system takes (for example, `When the HR Admin searches for "cierra"`).
> - **Then:** The observable result you assert (for example, `Then only matching active employee rows are displayed`).
> - **And:** Adds extra preconditions, actions, or checks without repeating `Given`, `When`, or `Then`.
>
> **Golden Rule (Behavior Over Implementation):** Write Gherkin about *what* the user does and sees, never *how* the HTML is wired.
> - **Bad (Imperative and brittle):** `When I click "#submit" and check if ".form-control:invalid" has red border`
> - **Good (Declarative and durable):** `When the user submits an invalid email format, Then the form stays open and displays an invalid-email error`
>
> Why? Later in Epic 4, Playwright scripts will read these exact scenarios as a test blueprint, and HTML IDs change far more often than business rules.

> [!example]+ 2. Step-by-Step Walkthrough (30 to 45 mins)
> Let's trace how a live UI flow maps cleanly into declarative Gherkin using [DemoQA Web Tables](https://demoqa.com/webtables).
> - [ ] Step 1: Open [DemoQA Web Tables](https://demoqa.com/webtables) in Chrome and press `F12` to open DevTools.
> - [ ] Step 2: Click **Add**, type `not-an-email` in **Email**, fill the remaining fields with valid text/numbers, and click **Submit**. Notice the form stays open and the Email input gets a red border (inspect it to see `border-color` or `:invalid`).
> - [ ] Step 3: Now translate that check into **Given-When-Then** *without* mentioning CSS borders or IDs:
>   - `Given` the HR Admin has opened the Add Employee form
>   - `When` they enter an invalid email format `"not-an-email"` and submit the form
>   - `Then` the record is not added to the table
>   - `And` the Email field indicates an invalid input error
> - [ ] Step 4: Next, close the modal and type `Vega` into the **Type to search** box. Observe how the table updates instantly from 3 rows to 1 matching row (`Cierra Vega`).
> - [ ] Step 5: Draft a mental `Given-When-Then` for that search flow: what was true *before* typing (`Given` existing employee records), what happened (`When` searching `"Vega"`), and what changed (`Then` only `Cierra Vega` appears).
> - [ ] Step 6: Clear the search box and type `zzzzzz` so zero rows appear. Notice the `"No rows found"` state. Think about how you would assert that empty state in a `Then` step.

> [!todo]+ 3. Hands-On Task (45 to 60 mins)
> Take the **HR Employee Directory** User Story and the concrete pre-dev rules you created in Lesson 1.1.3, and write **3 complete [[Gherkin]] Acceptance Criteria scenarios** inside **My Task Answers**:
>
> > **User Story:** *"As an HR Admin, I want to add new employees to the directory and search for them by keyword, so that I can quickly find and manage staff records."*
>
> Include these **3 distinct Scenarios** under one `Feature:` block:
> 1. **Scenario 1 (Happy Path):** Successfully adding a valid new employee to the directory.
> 2. **Scenario 2 (Negative / Validation Path):** Blocking a duplicate Work Email (or missing required field) with an exact inline error message.
> 3. **Scenario 3 (Search or Soft-Delete Edge Case):** Case-insensitive partial keyword search, zero-result empty state, or soft-delete hiding an inactive employee from search results (bonus challenge: test the rehire edge case we flagged!).
>
> **Strict Checklist Before Submitting:**
> - Every scenario has `Scenario:`, `Given`, `When`, and `Then` (using `And` where needed).
> - Use concrete sample values (like `"ada.lovelace@company.com"` or `"cie"`) instead of vague placeholders like `"valid data"`.
> - Zero HTML tags, CSS selectors, or element IDs (`#submit`, `<div>`, `rgb(220, 53, 69)`).
> - Proofread for typos before submitting!

### My Task Answers
*(Write your Feature and 3 Gherkin scenarios below)*
```gherkin
Feature: HR Employee Directory Management

  Scenario: 
    Given 
    When 
    Then 

  Scenario: 
    Given 
    When 
    Then 

  Scenario: 
    Given 
    When 
    Then 
```

> [!question]+ 4. Quick Check (Interview Prep)
> **Q1:** *"Why should Gherkin scenarios describe user behavior and business outcomes instead of clicking specific CSS selectors or checking HTML element IDs?"*
> **Q2:** *"When a developer asks 'How do we know when this User Story is done?', how do Acceptance Criteria in Given-When-Then format help both QA and developers?"*

### My Quick Check Answers
- **A1:** 
- **A2:** 
