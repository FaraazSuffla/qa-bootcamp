# QA Interview Question Bank

*Automatically populated from Sprint Quick Checks.*

## Sprint 1.1: Risk and Requirements

### Q1 (Lesson 1.1.1): *"Isn't QA just finding bugs at the end of a sprint? How do you explain the difference between QA and QC?"*
- **Your Answer:** QC is about product and detection (finding defects in finished or partially finished software). QA is about process and prevention (preventing defects before code is written through clear requirements, reviews, and standards).
- **Senior Polish Tip:** Open confidently: *"Actually, finding bugs at the end is Quality Control (QC). Quality Assurance (QA) starts much earlier..."*

### Q2 (Lesson 1.1.1): *"You have only 30 minutes before a release to test a new login and profile-settings update. How do you decide what to test first?"*
- **Your Answer:** Use Risk-Based Testing ($\text{Risk} = \text{Likelihood of Failure} \times \text{Business Impact}$) and execute tests from High to Low risk.
- **Senior Polish Tip:** Always anchor the framework to the concrete scenario: *"I'd test Login first because if it breaks, 100% of users are blocked (High Likelihood/High Impact), then critical profile-save actions, and leave minor UI styling for last."*

### Q1 (Lesson 1.1.2): *"What is the difference between SDLC and STLC, and when should QA get involved?"*
- **Your Answer:** SDLC is the process of building and deploying software, while STLC focuses on testing and quality verification. QA should be involved at every stage of the process.
- **Senior Polish Tip:** Say STLC runs **in parallel / alongside** SDLC (not as a late subset): *"SDLC covers the entire engineering journey from planning to maintenance, while STLC is the structured testing lifecycle QA runs alongside it, starting right in Requirement Analysis before any code is written."*

### Q2 (Lesson 1.1.2): *"What does 'Shift-Left Testing' mean, and can you give a real example of how you'd apply it on an Agile team?"*
- **Your Answer:** Shift-Left Testing means moving testing activities earlier in the SDLC to catch bugs and requirement ambiguities before coding starts. For example, holding a "Three Amigos" meeting (PO, Dev, QA) before a sprint to brainstorm checkout discount edge cases (expired codes, case sensitivity, stacked discounts) and write Given-When-Then Acceptance Criteria upfront.
- **Senior Polish Tip:** Keep a tight 20-second spoken version ready using a form you tested yourself (e.g., catching missing required-field indicators and future-date Date of Birth bugs in wireframes before Sprint coding begins).

### Q1 (Lesson 1.1.3): *"A Product Manager hands you a User Story that says: 'As a user, I want to upload a profile picture so my account feels personalized.' What 3 clarifying questions do you ask before sprint planning ends?"*
- **Your Answer:**
  1. **File Constraints and Validation:** What file formats (JPG, PNG, WebP) and maximum file size (e.g., 5MB) are allowed, and what error message appears on an unsupported file?
  2. **Image Processing and Display:** Will the system automatically crop, resize, or compress the image into a square or circle avatar, or do we need a cropping UI?
  3. **Lifecycle and Security:** Can users replace or delete an existing profile picture, and are uploaded files scanned for malicious content or inappropriate media?
- **Senior Polish Tip:** Good coverage of validation, rendering, and security. Keep one backup edge case in mind for follow-ups: what default avatar or broken-image fallback displays when a user has no photo or a slow network fails to load it?

### Q2 (Lesson 1.1.3): *"What is the difference between a 'happy path' and an 'edge case' in a user story, and why do developers sometimes miss edge cases?"*
- **Your Answer:** A happy path is the ideal, standard flow where everything works without errors (such as an HR Admin entering valid employee details and clicking save). An edge case is an unusual or boundary scenario at the extremes of normal use (such as a 100-character hyphenated name, a duplicate email, or losing internet mid-save). Developers often miss edge cases because they focus on core functional logic first under tight sprint deadlines, and anything missing from Acceptance Criteria gets assumed out of scope or overlooked.
- **Senior Polish Tip:** Lead with the 1-sentence contrast, give 1 concrete boundary example from your own testing, and frame the developer reason empathetically (time pressure and missing Acceptance Criteria, not carelessness).

### Q1 (Lesson 1.1.4): *"Why should Gherkin scenarios describe user behavior and business outcomes instead of clicking specific CSS selectors or checking HTML element IDs?"*
- **Your Answer:** Gherkin is a business specification, not an automation script. Focusing on user behavior keeps tests readable for non-technical stakeholders and prevents them from breaking every time a developer updates a CSS class or HTML ID.
- **Senior Polish Tip:** Strong, direct answer. If pressed in an interview, add one concrete contrast: keep selectors inside Page Objects or Playwright locators, and keep Gherkin anchored to user actions like *"submits an invalid email"*.

### Q2 (Lesson 1.1.4): *"When a developer asks 'How do we know when this User Story is done?', how do Acceptance Criteria in Given-When-Then format help both QA and developers?"*
- **Your Answer:** Given-When-Then acts as a shared contract before coding begins. Developers get clear boundaries on what to build, QA gets an exact test blueprint, and both know the story is "done" the moment all `Then` outcomes pass.
- **Senior Polish Tip:** Crisp framing. Emphasize that concrete values and exact error strings inside `Given`, `When`, and `Then` are what prevent "works on my machine" debates at Sprint review.

### Q3 (Lesson 1.1.4b): *"A junior teammate writes: 'Given an existing user is in the system, When I sign up with the same email, Then an error appears.' What 2 concrete flaws make this Gherkin scenario weak for developers and QA, and how would you ask them to tighten it?"*
- **Your Answer:** First, vague placeholders like "an existing user", "the same email", and "an error appears" leave developers guessing exact validation rules (like case sensitivity) and UI text. I would ask them to use concrete sample values (for example, `"david.chen@company.com"`) and quote the exact expected error message. Second, "sign up" blurs data entry with the submit action and fails to confirm the duplicate was blocked, so I would ask them to use a consistent third-person persona, add an explicit submit step with `And`, and assert both that the record is not saved and that the error displays.
- **Senior Polish Tip:** Strong code-review tone. In an interview, also mention isolating the tested variable (for example, changing the duplicate user's name while keeping only the email identical so the test strictly verifies email uniqueness).
