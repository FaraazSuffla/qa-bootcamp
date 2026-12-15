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
