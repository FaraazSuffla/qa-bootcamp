# User Story

**Definition:** A User Story is a short Agile requirement written from the end user's perspective, usually following the format: *"As a [user role], I want [action or feature], so that [business value]."* It captures *who* wants a capability and *why*, intentionally leaving technical details and edge cases to be refined collaboratively by Product, Development, and QA.

**Real-World QA / Automation Example:**
Given the story *"As an HR Admin, I want to add new employees to the directory and search for them by keyword, so that I can quickly find and manage staff records,"* a QA engineer scans it before coding using 5 lenses: Inputs and Boundaries (allowed characters in names, min/max Age), Required vs. Optional fields, Error and Edge States (duplicate Work Email, zero-result search), Permissions and Roles (who can view salaries or delete records), and System and Persistence (soft delete vs. hard delete). Turning those answers into clear [[Acceptance Criteria]] lets engineers write accurate tests before code hits staging.

**Interview Tip:**
Explain that User Stories are invitations to a conversation, not complete specifications. Walk the interviewer through how you interrogate nouns and verbs in a story to expose missing edge cases during backlog refinement.

**Learned In:** [[Sprint-1.1-Risk-And-Requirements]]
