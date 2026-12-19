# Acceptance Criteria

**Definition:** Acceptance Criteria are the specific, testable conditions a [[User Story]] must satisfy before the Product Owner can mark it Done. They remove guesswork between Product, Development, and QA by defining exact inputs, boundaries, and expected error messages before coding starts.

**Real-World QA / Automation Example:**
On the SauceDemo login screen, a vague requirement like "blocked users cannot log in" leaves the UI behavior undefined. A sharp Acceptance Criterion states: when `"locked_out_user"` submits the password `"secret_sauce"`, login is denied, the user remains on the login page, and the exact error banner `"Epic sadface: Sorry, this user has been locked out."` appears. Both the developer and the Playwright test suite now have one shared target.

**Interview Tip:**
Explain that Acceptance Criteria belong in the story before development starts, not written retroactively after testing. Mention that concrete sample inputs and exact quoted error messages prevent "works on my machine" disagreements during Sprint review.

**Learned In:** [[Sprint-1.1-Risk-And-Requirements]]
