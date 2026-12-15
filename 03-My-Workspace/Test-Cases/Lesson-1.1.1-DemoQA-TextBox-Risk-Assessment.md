# Lesson 1.1.1 Artifact: QA vs. QC and Risk Assessment (DemoQA Text Box)

**Target URL:** https://demoqa.com/text-box  
**Sprint:** [[Sprint-1.1-Risk-And-Requirements]]  
**Concepts:** [[Quality Assurance (QA)]], [[Quality Control (QC)]], [[Risk-Based Testing]]

---

## 1. QA vs. QC Classification

### QA (Prevention) Questions (Before Coding)
1. Should there be a limit to the number of characters a user is allowed to enter in the text boxes?
2. Should the user be allowed to type text alongside numerical and special characters?

### QC (Detection) Checks (Against Live Form)
1. Did the Email field display an error when an incompatible email (`not-an-email`) was entered?
2. Does the Submit button allow submitting blank forms?

---

## 2. Risk Assessment ("Contact Support / Update Billing Profile" Scenario)

| # | Failure Scenario / Risk | Rating | Justification (Likelihood and Impact) |
|---|-------------------------|--------|-------------------------------------|
| 1 | Empty output box below Submit looks like an unclickable text box | **Low** | Visual/styling issue with no functional harm (note: also check likelihood of user confusion). |
| 2 | Allowing blank form submissions | **Medium** | Support agents can skip occasional blank tickets, though high likelihood of accidental clicks/bots could raise impact. |
| 3 | Unstructured/unspecified address field layout and required info | **High** | High likelihood of inconsistent user input causing shipping delays or misrouted deliveries. |

---

## 3. Observed Behavior
- The **Full Name** input field allows numerical characters to be entered and submitted.
