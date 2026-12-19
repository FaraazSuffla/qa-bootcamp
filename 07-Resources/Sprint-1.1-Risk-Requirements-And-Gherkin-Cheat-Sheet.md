# Sprint 1.1 Cheat Sheet: Risk, Requirements, and Gherkin

**Sprint:** [[Sprint-1.1-Risk-And-Requirements]]  
**Related Concepts:** [[QA Mindset]], [[Quality Assurance (QA)]], [[Quality Control (QC)]], [[Risk-Based Testing]], [[SDLC]], [[STLC]], [[Shift-Left Testing]], [[User Story]], [[Acceptance Criteria]], [[Gherkin]], [[Given-When-Then]]

---

## 1. QA vs. QC Quick Reference

| Dimension | Quality Assurance (QA) | Quality Control (QC) |
| :--- | :--- | :--- |
| **Focus** | Process and prevention | Product and detection |
| **Timing** | Before and during development | On working or finished software |
| **Goal** | Stop defects from being introduced | Catch defects before release |
| **Practical Example** | Asking about duplicate emails and soft-delete rules during refinement | Submitting `"DAVID.CHEN@company.com"` and verifying the error banner |

---

## 2. Risk-Based Testing Matrix

$$\text{Risk} = \text{Likelihood of Failure} \times \text{Business Impact}$$

Always justify risk ratings with **both** halves of the formula.

| Priority | Likelihood and Impact Profile | What to Test First |
| :--- | :--- | :--- |
| **High** | Frequent user flow or serious revenue, security, or data loss impact | Login, checkout, payments, duplicate records, data corruption |
| **Medium** | Moderate likelihood or recoverable inconvenience with a workaround | Search filters, secondary form validations, inline help text |
| **Low** | Rare trigger and minimal business harm | Minor visual spacing, footer links, static copy tweaks |

---

## 3. SDLC vs. STLC Alignment and Shift-Left Checklist

STLC runs **in parallel** with SDLC, starting on day one of requirements rather than waiting for coding to finish.

1. **Requirement Analysis:** Spot missing boundaries, error states, and permissions. Write concrete questions tied to actual UI fields.
2. **Test Planning:** Prioritize high-risk flows, pick browsers and tools, and scope what will and will not be tested.
3. **Test Case Design:** Prepare positive, negative, and boundary test data (for example, 9, 10, and 11 digits for a 10-digit phone field).
4. **Test Environment Setup:** Confirm staging URL, test accounts, seed records, and reset strategy.
5. **Test Execution:** Run scripted and exploratory checks, capture evidence, and log reproducible bugs.
6. **Test Closure:** Summarize pass/fail coverage, open risks, and lessons learned.

**Three Amigos Shift-Left Questions:**
- What inputs are required versus optional, and how should missing fields be shown?
- What exact inline error message appears on invalid or duplicate data?
- How do two business rules interact (for example, soft-delete plus unique Work Email on a rehire)?

---

## 4. Five-Lens User Story Ambiguity Checklist

Scan every [[User Story]] through these 5 lenses before Sprint commitment:

1. **Inputs and Boundaries:** Character sets, min/max lengths, numeric ranges, whitespace trimming.
2. **Required vs. Optional:** Mandatory markers, empty submissions, default values.
3. **Error and Edge States:** Duplicate entries, zero-result empty states, dropped network requests, double-clicks.
4. **Permissions and Roles:** Who can create, edit, view sensitive fields, or delete records?
5. **System and Persistence:** Hard delete vs. soft delete (`Status = Inactive`), audit trails, sorting order, confirmation dialogs.

---

## 5. Gherkin (Given-When-Then) Syntax and Template

| Keyword | Purpose | Rule of Thumb |
| :--- | :--- | :--- |
| `Feature:` | High-level capability under test | One business feature per file |
| `Scenario:` | One specific rule or behavior | Single-purpose title, no `"or"` lists, no trailing period |
| `Given` | Starting state or precondition | Seed only records that `When` and `Then` actually test |
| `When` | Action taken by user or system | Include the explicit submit, save, or search trigger |
| `Then` | Observable expected outcome | Quote exact error copy and verify changed state |
| `And` | Extra precondition, action, or assertion | Use separate `And` lines instead of `, and` chains |

### Copy-Paste Gherkin Template

```gherkin
Feature: [Feature Name]

  Scenario: [Single concrete rule being verified]
    Given [exact starting state and seeded concrete data]
    And [additional precondition if needed]
    When [consistent third-person persona enters concrete input]
    And [explicit submit, save, or search action]
    Then [primary observable outcome or blocked persistence]
    And [exact quoted error text or negative assertion]
```

### Pre-Commit Gherkin Audit Checklist
- [ ] One rule per `Scenario:` title (zero prompt `"or"` phrasing or meta-hints in parentheses).
- [ ] Concrete sample inputs and exact quoted error messages (no vague placeholders).
- [ ] Variable isolated when testing a single constraint (for example, distinct name with duplicate email).
- [ ] Every record seeded in `Given` is tested by `When` and asserted in `Then` or `And`.
- [ ] Consistent persona and domain naming throughout (no switching between `I` and `the HR Admin`).
- [ ] Zero HTML tags, CSS classes, or element IDs inside scenario steps.
