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
