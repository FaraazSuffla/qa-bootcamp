# Missed Edge Cases and Error Log

*A running log of edge cases, bugs, and coding mistakes caught during Sprint reviews.*

## Sprint 1.1: Risk and Requirements

### Lesson 1.1.1: QA vs. QC and Risk-Based Testing (DemoQA Text Box)
- **Incomplete Risk Justification (Missing Likelihood):** Risk is $\text{Likelihood} \times \text{Impact}$. Justifications must state *both* how likely the failure is to occur and what the business impact would be (e.g., blank-form submission can escalate from Medium to High risk if bots or accidental Enter clicks flood a queue).
- **Silent / Unclear Validation Feedback:** On DemoQA Text Box, entering `not-an-email` turns the border red without showing any descriptive error text. That is an accessibility and usability gap easy to miss when only checking if submission succeeded.
- **Name Field Nuances and Free-Text Security:** While `Full Name` accepting digits (`123`) is worth questioning, remember valid names can include hyphens, apostrophes, and accents (`O'Connor`, `Jean-Luc`), while unvalidated free-text inputs carry max-length and XSS/script-injection risks.
- **Report Clarity:** Proofread typos in risk/bug write-ups (`black` vs `blank`, `more` vs `move`) so developers never misread a defect report.

### Lesson 1.1.2: SDLC vs. STLC and Shift-Left Testing (DemoQA Practice Form)
- **Generic STLC Labels vs. Feature-Specific Actions:** Writing *"Define the test plan"* or *"Prepare test data"* is too abstract for real engineering work. Always tie STLC actions to concrete product details (e.g., *"Verify 10-digit vs. international mobile rules"* or *"Generate 9/10/11-digit boundary test data"*).
- **Dictating Instead of Collaborating:** Never frame Shift-Left feedback as *"I'd tell them to fix X."* Ask collaborative questions that expose hidden business rules (e.g., *"Should Date of Birth block future dates, and is there a minimum age like 13+ or 16+?"*).
- **Uniquely Tailoring Impact and Proofreading:** Explain the *specific* rework cost per flaw (UI + backend + DB cleanup) rather than reusing one generic sentence, and proofread before submitting (`princess` → `process`, `bubs` → `bugs`, `manger` → `manager`, `inst` → `isn't`).

### Lesson 1.1.3: Reading User Stories and Spotting Ambiguity (HR Directory / DemoQA Web Tables)
- **Referencing Non-Existent UI Fields:** Mentioned `phone number` inside the Risk analysis for DemoQA Web Tables even though the form only contains `First Name`, `Last Name`, `Email`, `Age`, `Salary`, and `Department`. Always verify field names against the actual UI or wireframe.
- **Gap-to-Question Alignment and Paste Checks:** Pasted the revised Question into the `Gap` slot on Item 3, and left extra issues raised in Gaps (#2 deletion behavior, #4 zero-result search states) unanswered in the matching Questions. Every Gap point needs a matching Question with concrete options.
- **Cross-Rule Edge Cases (Rehires and Whitespace):** When combining unique Work Email rules with Soft Delete (`Status = Inactive`), verify what happens when a former employee is rehired with the same email. For minimum-character search rules (`>= 2` chars), test whether leading spaces (`"   "`) get trimmed first.
- **Proofreading Artifacts:** Watch copy-paste leftovers (`and Last Name and Last Name`, `4. -`, `whats`, `persons`, `a entry`).

### Lesson 1.1.4 (Attempt 1): Writing Gherkin Acceptance Criteria (HR Employee Directory)
- **Vague Placeholders Instead of Testable Data:** Writing `"valid required and or optional infomation"`, `"a specific Work Email"`, or `"the exact inline error message"` leaves Acceptance Criteria untestable. Always use concrete values and exact quoted messages from business rules.
- **Prompt Fragments and Meta-Hints Inside Scenarios:** Leaving `"or"` option lists in `Scenario:` titles and parenthetical hints like `(even with different uppercase/lowercase letters if you want to test case-insensitivity)` breaks executable specification clarity. Each scenario must test one concrete rule with one clear title.
- **Unused `Given` Data and Unverified Negative Assertions:** Seeding a soft-deleted employee (`"Alden Cantrell"`) and searching `"cie"` never proves the inactive employee is hidden because `"cie"` would not match them anyway. Ensure `When` actually exercises the seeded edge case, and use `And` in `Then` to verify non-matching or inactive records stay hidden.
- **Missing Trigger Actions, `And` Steps, and Consistent Voice:** Omitting the form submission in `When`, joining multiple checks with `, and` instead of `And`, and switching between `the HR Admin` / `directory` and `I` / `Web Tables page` reduces readability and professionalism.

### Lesson 1.1.4b (Passed): Isolating Variables in Negative Gherkin Tests
- **Duplicate-Email Variable Isolation:** When testing a unique Work Email rule, avoid reusing the existing employee's exact `First Name` and `Last Name` (`"David Chen"` + `"DAVID.CHEN@company.com"`). Using a distinct name with the duplicate email guarantees the test isolates the email uniqueness check instead of accidentally passing on a full-name duplicate rule.
