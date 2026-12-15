# Lesson 1.1.2 Artifact: STLC Mapping and Shift-Left Analysis (Student Registration Form)

**Target URL:** https://demoqa.com/automation-practice-form  
**Sprint:** [[Sprint-1.1-Risk-And-Requirements]]  
**Concepts:** [[SDLC]], [[STLC]], [[Shift-Left Testing]], [[Risk-Based Testing]]

---

## 1. STLC Mapping (Phases 1–3)

- **Phase 1 (Requirement Analysis):**
  1. Define a testable scope for all Student Registration Form fields and submission states.
  2. Spot ambiguities in validation rules, field constraints, and error handling before coding begins.
- **Phase 2 (Test Planning):**
  1. Define the test plan, priorities ([[Risk-Based Testing]]), and coverage goals.
  2. Define the tools and target browsers/environments needed for execution.
- **Phase 3 (Test Case Design):**
  1. Write test cases and automation scripts covering positive, negative, and boundary inputs.
  2. Prepare realistic test data (valid/invalid mobile numbers, emails, dates, and attachments).

---

## 2. Shift-Left Defect Prevention

1. **Missing Required vs. Optional Field Indicators**
   - **Ambiguity/Flaw:** The form does not visually indicate which fields are required versus optional prior to submission.
   - **Clarifying Question (PM/Dev):** Should required fields display a clear indicator (e.g., `*` or `(Required)`) and descriptive error text so users know what must be filled out before submitting?
   - **Why Catching It Early Saves Rework:** Developers can build accessible labels, visual markers, and validation rules on Day 1 rather than retrofitting the UI and validation logic later alongside high-priority bugs.

2. **Date of Birth Accepts Future Dates**
   - **Ambiguity/Flaw:** The Date of Birth picker allows selecting dates in the future.
   - **Clarifying Question (PM/Dev):** Should Date of Birth block future dates, and is there a minimum or maximum age requirement (e.g., 13+ or 16+) for student registration?
   - **Why Catching It Early Saves Rework:** Aligning on date boundaries early lets developers implement both frontend datepicker restrictions and backend validation before bad test or user data enters the system.
