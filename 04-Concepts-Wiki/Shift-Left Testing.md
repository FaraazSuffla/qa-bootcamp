# Shift-Left Testing

**Definition:** Shift-Left Testing is the practice of moving testing and quality-prevention activities earlier ("left") on the [[SDLC]] timeline into requirements, design, and early coding. Catching a flaw or ambiguity before code is written takes minutes instead of days of rework after deployment.

**Real-World QA / Automation Example:**
During backlog refinement ("Three Amigos" with PO, Dev, and QA) for a registration form, the QA engineer notices the wireframe lacks a maximum date rule on Date of Birth and clear required-field markers. Flagging those two gaps before Sprint coding starts prevents invalid database records and UI rework later. When reviewing a [[User Story]] before coding, applying the 5 QA Question Lenses (Inputs and Boundaries, Required vs. Optional, Error and Edge States, Permissions and Roles, and System and Persistence) also uncovers cross-rule edge cases early, such as whether a soft-deleted employee's email blocks a future rehire. In CI/CD, running fast Playwright unit/API checks on every Pull Request shifts automated feedback left too.

**Interview Tip:**
Pair a clear definition with a concrete Agile example (such as reviewing user stories in a Three Amigos session or catching validation gaps in mockups) to show you prevent bugs proactively, not just log them late.

**Learned In:** [[Sprint-1.1-Risk-And-Requirements]]
