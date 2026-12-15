# Risk-Based Testing

**Definition:** Risk-Based Testing is a prioritization strategy that allocates limited testing time and effort to features based on their level of risk, calculated as $\text{Risk} = \text{Likelihood of Failure} \times \text{Business Impact}$. Because exhaustive testing is impossible, high-risk flows are tested first and most thoroughly.

**Real-World QA / Automation Example:**
With 30 minutes before a release, a QA engineer tests Login and Checkout payment processing first (High Likelihood/High Impact), tests profile updates next (Medium), and defers minor footer spacing tweaks (Low). During [[STLC]] Test Planning for a multi-field form, Risk-Based Testing also guides which inputs (like Mobile Number, Date of Birth, and Submit) get prioritized for deep negative testing and core Playwright CI smoke coverage.

**Interview Tip:**
Always explain **both** variables: *Likelihood* (how often or easily it can fail) and *Impact* (how badly it hurts users or revenue). Give a concrete example of what you would test first under a tight deadline.

**Learned In:** [[Sprint-1.1-Risk-And-Requirements]]
