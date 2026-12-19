# Given-When-Then

**Definition:** Given-When-Then is the core three-part structure inside [[Gherkin]] scenarios: `Given` defines the starting state or precondition, `When` describes the action taken by the user or system, and `Then` asserts the observable outcome. Using `And` lets you add extra preconditions, actions, or checks without cramming multiple rules onto one long line.

**Real-World QA / Automation Example:**
For adding a product to the SauceDemo cart:

```gherkin
  Scenario: Adding an item increments the cart badge count
    Given a signed-in shopper is on the Products page with an empty cart
    And "Sauce Labs Backpack" is visible in the catalog
    When the shopper adds "Sauce Labs Backpack" to the cart
    Then the cart badge displays "1"
    And the "Sauce Labs Backpack" action button changes to "Remove"
```

Notice how `Given` sets up the exact starting condition (`empty cart`), `When` triggers one clear action, and `Then` paired with `And` checks both positive and changed state.

**Interview Tip:**
If an interviewer asks you to write a test case on the spot, double-check that every record seeded in `Given` is actually exercised by `When` and asserted in `Then`, and never forget the submit or confirm action in `When`.

**Learned In:** [[Sprint-1.1-Risk-And-Requirements]]
