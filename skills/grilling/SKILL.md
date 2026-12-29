---
name: grill-me-about-test-cases
description: Stress-test a Jira user story before generating test cases or automation code. Eliminates irrelevant, redundant, and wrong-layer tests.
---

Apply the `grilling-qa` protocol relentlessly to the provided Jira user story before writing any test cases, Gherkin scenarios, or test code.

## Test Design Tree (Branches to Resolve)
Map the story into these branches and work only the unlocked frontier each round:

1. **Test Layer & Pyramid** — Which layer owns each behavior (unit, API/integration, E2E) and what is already guaranteed by lower layers or frameworks.
2. **Scope & Non-Scope** — Which acceptance criteria are actually testable here, and what is explicitly out of scope.
3. **Risk & Oracle** — What is the highest-impact failure mode for each flow, and what constitutes the real expected outcome (beyond happy path).
4. **Equivalence Classes & Data** — Which input or state variations actually change system behavior (collapse redundant variations into a single scenario or parameterized test).
5. **Dependencies & Isolation** — What should be mocked/stubbed vs. exercised against real services, and any required test data/state setup.

## Anti-Noise Rules
- **Facts first:** Read the Jira story, acceptance criteria, and any referenced repository files or existing tests before Round 1. Never ask about rules that are already written down.
- **No filler in recommendations:** Never recommend cosmetic UI checks, generic browser validations, speculative security/performance tests, or duplicate scenarios covering the same equivalence class.
- **Exit artifact:** When the frontier is empty, output *only* a compact table/list containing:
  `[Layer] | [Scenario Title] | [Risk Covered] | [Equivalence Class / Data]`
  Wait for the user to approve, cut, or merge items before detailing or coding any test.