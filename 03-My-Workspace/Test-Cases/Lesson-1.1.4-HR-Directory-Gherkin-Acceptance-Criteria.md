# Lesson 1.1.4 Artifact: HR Directory Gherkin Acceptance Criteria

**Target Model:** https://demoqa.com/webtables  
**Sprint:** [[Sprint-1.1-Risk-And-Requirements]]  
**Concepts:** [[Acceptance Criteria]], [[Gherkin]], [[Given-When-Then]], [[User Story]]

---

## User Story Under Review
> *"As an HR Admin, I want to add new employees to the directory and search for them by keyword, so that I can quickly find and manage staff records."*

---

## Gherkin Acceptance Criteria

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

---

## Rule Traceability Notes

- **Scenario 1 (Happy Path Creation):** Covers required fields (`First Name`, `Last Name`, `Work Email`), optional field (`Department`), persistence, and visibility in the `Employee Directory`.
- **Scenario 2 (Lesson 1.1.3 Rule 1: Duplicate Work Email):** Verifies case-insensitive unique Work Email validation, blocked persistence, and exact inline error copy (`"An employee with this email address already exists."`). *(Future tightening tip: pair a distinct name such as `"Daniel Brooks"` with `"DAVID.CHEN@company.com"` to strictly isolate email uniqueness from full-name matching.)*
- **Scenario 3 (Lesson 1.1.3 Rules 2 and 3: Partial Search and Soft Delete):** Pairs active `"Tariq Hassan"` with soft-deleted `"Tariq Patel"` (`Status = Inactive`) and searches `"ta"` to verify the 2-character threshold, lowercase matching, and inactive-record exclusion in one focused test.
