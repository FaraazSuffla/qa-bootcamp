# Interactive Lesson 1.2.1: Test Levels and the Test Pyramid
**Epic:** Epic 1: The QA Mindset and Manual Testing Foundations | **Sprint:** 1.2: QA Foundations and Traceability | **Status:** In Progress

> [!abstract]+ Learning Objectives
> By the end of this lesson, you will be able to:
> - Distinguish the 4 core [[Test Levels]] ([[Unit Testing]], [[Integration Testing]], [[System Testing]] / E2E, and [[User Acceptance Testing (UAT)]]).
> - Explain how the [[Test Pyramid]] balances feedback speed, maintenance cost, and user confidence.
> - Assign concrete SauceDemo features to the right test level and diagnose an inverted "Ice Cream Cone" test suite.

> [!info]+ 1. Concept (15 to 20 mins)
> Professional teams do not verify every bug through a slow web browser. They split checks across four **[[Test Levels]]**:
>
> 1. **[[Unit Testing]]:** Tests one isolated function or method in memory (runs in milliseconds, usually written by developers, mocks external dependencies).
>    - *Example:* Verifying `calculate_tax(29.99, 0.08)` returns `2.40`.
> 2. **[[Integration Testing]]:** Tests how two or more modules, APIs, or services work together (runs in seconds).
>    - *Example:* Verifying the Cart service saves an item to the database and returns the updated item count to the Checkout API.
> 3. **[[System Testing]] (End-to-End / E2E):** Tests the complete integrated application from a real user's perspective across UI, API, and data layers (slower and higher maintenance, but highest real-user confidence).
>    - *Example:* Opening SauceDemo in Chrome, logging in, adding a backpack, completing checkout, and seeing `"Thank you for your order!"`.
> 4. **[[User Acceptance Testing (UAT)]]:** Business stakeholders or product owners verify the finished feature meets real business workflows before launch.
>
> **The [[Test Pyramid]]** organizes those levels by speed and cost:
> - **Wide Base (Unit Tests):** Fast, cheap, pinpoint exact broken lines of code.
> - **Solid Middle (Integration and API Tests):** Catch contract mismatches between services, databases, and state without slow browser rendering.
> - **Small Peak (System / E2E UI Tests):** Cover only critical, high-risk user journeys through a real browser.
>
> **The Anti-Pattern (Ice Cream Cone):** When a team writes hundreds of slow UI tests and almost no unit tests, the pyramid flips upside down. Builds stretch to 45 minutes, unrelated browser timeouts fail pull requests, and developers stop trusting the test suite.

> [!example]+ 2. Step-by-Step Walkthrough (30 to 45 mins)
> Let's trace a live e-commerce flow on [SauceDemo](https://www.saucedemo.com/) and spot where each check belongs in the pyramid.
> - [ ] Step 1: Open [SauceDemo](https://www.saucedemo.com/) in Chrome, open DevTools (`F12`), and log in with `standard_user` and `secret_sauce`.
> - [ ] Step 2: Click **Add to cart** on **Sauce Labs Backpack** (`$29.99`) and watch the cart badge update to `1`. Note how the UI button swaps from `Add to cart` to `Remove`.
> - [ ] Step 3: Click the cart icon, click **Checkout**, enter any First Name, Last Name, and Postal Code, and click **Continue**.
> - [ ] Step 4: Inspect the **Checkout: Overview** screen (`Item total: $29.99`, `Tax: $2.40`, `Total: $32.39`). Ask yourself: should checking 20 different tax rounding combinations happen through slow browser clicks (E2E) or inside fast Unit tests?
> - [ ] Step 5: Click **Finish** and observe `"Thank you for your order!"`. Notice how this single critical happy-path journey earns a place at the top of the Test Pyramid as an E2E test.

> [!todo]+ 3. Hands-On Task (45 to 60 mins)
> Complete both parts inside **My Task Answers**:
>
> **Part 1: Classify 6 SauceDemo Checks by Test Level**  
> For each check below, choose the best primary level (`Unit`, `Integration`, `System / E2E`, or `UAT`) and write a 1-sentence justification explaining why that level fits best (speed, scope, or business goal):
> 1. Verifying the checkout math function calculates 8% tax and rounds to 2 decimal places across 15 different item prices.
> 2. Verifying that adding 2 items on the Inventory page persists those exact 2 items and quantities when the Cart component loads state.
> 3. Verifying a shopper can log in as `standard_user`, add `Sauce Labs Backpack`, complete the Checkout form, and reach `"Thank you for your order!"` in a real browser.
> 4. Verifying the `locked_out_user` account is rejected by the authentication check and returns the locked-out error message.
> 5. Verifying the product price-sorting logic orders an array of item prices from lowest to highest, including ties and decimal values.
> 6. Product Manager and Marketing lead walking through the staging SauceDemo checkout copy, shipping label wording, and order confirmation screen before a Black Friday launch.
>
> **Part 2: Diagnose an Anti-Pattern (Engineering Judgement)**  
> A startup's test suite has **400 Playwright UI tests**, **20 integration tests**, and **15 unit tests** (an Ice Cream Cone). Every pull request waits 45 minutes for CI and fails randomly on unrelated UI timeouts.
> - List **2 concrete risks** this test suite creates for the engineering team.
> - Recommend **2 specific actions** you would propose as a QA Engineer to rebalance coverage toward a healthy [[Test Pyramid]].

### My Task Answers
**Part 1: Test Level Classification**
1. 
2. 
3. 
4. 
5. 
6. 

**Part 2: Ice Cream Cone Diagnosis**
- **Risk 1:** 
- **Risk 2:** 
- **Action 1:** 
- **Action 2:** 

> [!question]+ 4. Quick Check (Interview Prep)
> **Q1 (New):** *"If Unit tests are so fast and cheap, why don't we skip System / E2E tests altogether and write 100% Unit tests?"*
> **Q2 (Spaced Repetition, Sprint 1.1):** *"You join a feature kickoff where the Product Manager only wrote a 2-sentence User Story. How do Shift-Left Testing and Given-When-Then Acceptance Criteria help before any developer writes code?"*

### My Quick Check Answers
- **A1:** 
- **A2:** 
