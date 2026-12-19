# Gherkin

**Definition:** Gherkin is a structured plain-English syntax used to write [[Acceptance Criteria]] as readable, executable specifications. It organizes rules with keywords such as `Feature`, `Scenario`, `Given`, `When`, `Then`, and `And` so both technical and non-technical teammates share one clear behavior contract.

**Real-World QA / Automation Example:**
Instead of referencing fragile HTML selectors like `#user-name` or `#login-button`, a declarative Gherkin scenario for SauceDemo login looks like this:

```gherkin
Feature: SauceDemo Authentication

  Scenario: Locked-out user is blocked from logging in
    Given a shopper is on the SauceDemo login page
    When the shopper logs in with username "locked_out_user" and password "secret_sauce"
    Then the shopper remains on the login page
    And the error banner displays "Epic sadface: Sorry, this user has been locked out."
```

CSS IDs and classes stay inside automation page objects or Playwright locators, so UI styling refactors never break the business specification.

**Interview Tip:**
Keep each `Scenario` focused on a single rule with one clear title, concrete test data, and zero parenthetical notes or prompt placeholders.

**Learned In:** [[Sprint-1.1-Risk-And-Requirements]]
