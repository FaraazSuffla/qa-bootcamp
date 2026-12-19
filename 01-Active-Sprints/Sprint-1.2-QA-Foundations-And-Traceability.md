---
epic: 1
sprint: 1.2
status: in-progress
---

# Sprint 1.2: QA Foundations and Traceability

**Goal:** Master how teams layer quality across [[Test Levels]] and the [[Test Pyramid]], choose the right test type ([[Smoke Testing]], [[Sanity Testing]], [[Regression Testing]], and non-functional checks), manage defects through the [[Defect Lifecycle]], and map requirements to test coverage with a [[Requirements Traceability Matrix (RTM)]].

## Sprint Progress
- [ ] **Lesson 1.2.1:** [[Test Levels]] and the [[Test Pyramid]]
- [ ] **Lesson 1.2.2:** Core [[Test Types]] ([[Smoke Testing]], [[Sanity Testing]], [[Regression Testing]], Functional vs. Non-Functional)
- [ ] **Lesson 1.2.3:** The [[Defect Lifecycle]] and Bug Triage Workflow
- [ ] **Lesson 1.2.4:** Building a [[Requirements Traceability Matrix (RTM)]]

---

## Lesson 1.2.1: [[Test Levels]] and the [[Test Pyramid]]

### 1. Concept
- **[[Test Levels]]:** Four progressive scopes of verification: [[Unit Testing]] (isolated functions), [[Integration Testing]] (modules, APIs, and state working together), [[System Testing]] / E2E (complete user journeys across the running app), and [[User Acceptance Testing (UAT)]] (business stakeholders confirming readiness before launch).
- **[[Test Pyramid]]:** A healthy test strategy keeps a wide base of fast Unit tests, a solid middle layer of Integration and API tests, and a small, focused peak of critical E2E UI tests. Inverting it into an **Ice Cream Cone** (hundreds of slow UI tests, almost no unit tests) causes long CI waits and flaky builds.

### Senior Engineer Review
*(Pending your submission!)*
