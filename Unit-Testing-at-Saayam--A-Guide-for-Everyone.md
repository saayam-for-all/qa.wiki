# Saayam QA Guide: Unit Testing

Welcome to the Saayam Unit Testing Guide. This page explains what unit testing is, how it is organized across our repositories, and how we monitor testing health as a team.

At Saayam, quality is a shared responsibility. Engineers write the tests, QA tracks the coverage, and the product and design teams rely on the results when determining what is safe to ship. This guide is designed so that anyone involved in the project—regardless of their technical background—can follow along.

Please review the section relevant to your role before contributing.

---

## The Division of Responsibilities

- **Engineers** — Write and maintain unit tests alongside the code they ship. A feature is not complete without them.
- **QA** — Maintains the Unit Test Inventory, monitors pass rates and coverage trends, and raises the alarm when a repository drifts.
- **Product / Tech Leads** — Define acceptance criteria clearly enough that they can actually be tested.

---

## What is a Unit Test?

Think about baking a layered cake. Before assembling and icing it, you taste the individual components — is the sugar actually sugar and not salt? Did the sponge rise?

A unit test does the same thing for code.

A **unit** is the smallest independent piece of code that does one job: validating an email address, calculating a distance, formatting a date. A **unit test** is a small automated script that checks whether that one piece behaves correctly, including in the awkward cases.

### Why we do it

| Reason | What it means in practice |
|---|---|
| **Bugs get cheaper the earlier you find them** | Fixing a bad ingredient in the mixing bowl costs nothing. Fixing it after the cake is served is a different conversation. |
| **Changes stop being risky** | When someone adds a feature, the suite runs in seconds and tells us whether something that used to work just broke. |
| **Tests document behaviour** | A test describes what the code is supposed to do — and unlike a wiki page, it fails loudly when it goes out of date. |

> **Note:** Unit tests cover individual pieces in isolation. They do not replace end-to-end testing — see the [Playwright E2E Testing Guide](Playwright-E2E-Testing-Guide) for browser-level coverage.

---

## The Saayam Testing Landscape

Saayam is split across independent repositories, each with its own stack and testing tools.

| Layer | Repositories | Stack | Test Framework | What It Covers |
|---|---|---|---|---|
| **Client** | `webapp`, `mobileapp` | JavaScript / React Native | Jest / Vitest + React Testing Library | Buttons, forms, screens, user interactions |
| **API** | `apis` | JavaScript (AWS API Gateway) | Jest | Gateway routes and serverless entry points |
| **Service** | `request`, `volunteer`, `spatial`, `communications`, `data`, `ai` | Java (Spring Boot), Python | JUnit 5, Pytest | Business logic, data processing, request–volunteer matching, AI models |
| **Data** | `database` | PostgreSQL (PL/pgSQL) | pgTAP *(planned)* | Integrity rules, functions, triggers |
| **Platform** | `devsecops` | YAML / CI scripts | Pipeline config checks | Deployment pipelines and automation health |

---

## The Unit Testing Workflow

```mermaid
flowchart LR
    A[Issue assigned] --> B[Write code + unit tests]
    B --> C[Run suite locally]
    C --> D{All passing?}
    D -- No --> B
    D -- Yes --> E[Open PR]
    E --> F[CI runs full suite]
    F --> G{CI green?}
    G -- No --> B
    G -- Yes --> H[Review and merge]
    H --> I[QA updates Unit Test Inventory]
```

---

## How We Measure Test Health

We maintain a central **Unit Test Inventory** (`Saayam Unit Test Inventory Colored.xlsx`) tracking the same metrics for every repository.

| Metric | What it tells us |
|---|---|
| **Test Files** | How many test files exist in the repository. |
| **Test Cases** | Individual scenarios being checked. One email validator might have two — accepts a valid address, rejects an invalid one. |
| **Passing / Failing / Skipped** | Results from the most recent automated run. A growing "skipped" count usually means a test was disabled instead of fixed. |
| **Pass Rate** | Percentage passing. Target is at or near 100%. A falling pass rate means something merged that should not have. |
| **Line Coverage %** | How much application code the tests actually exercise. At 80%, roughly 8 lines in 10 are checked automatically. |

> **Immediate Action:** If a repository's pass rate drops below 100% or coverage falls between inventory updates, raise it with the QA guild before the next release cut. Do not disable a failing test to restore a green build.

**A caution on coverage.** Coverage is a signal, not a target. A repository at 90% coverage with shallow assertions can still miss real bugs, while 60% coverage on the highest-risk logic may be genuinely healthier. Read the number alongside what is actually being asserted.

---

## Running and Counting Tests

A cheat sheet for anyone verifying a repository or updating the inventory.

### 1. Java Services — `request`, `volunteer`

```bash
mvn -q test                                     # run tests (counts appear in Surefire output)
find src/test/java -name '*Test.java' | wc -l   # count test files
mvn jacoco:report                               # coverage -> target/site/jacoco/index.html
```

### 2. Python Services — `spatial`, `communications`, `data`, `ai`

```bash
pytest --collect-only -q | tail -1              # count test cases
pytest --cov=. --cov-report=term                # run with coverage
```

### 3. JavaScript / React — `webapp`, `mobileapp`, `apis`

```bash
npx jest --listTests | wc -l                    # count test files
npx jest --ci --json --outputFile=res.json      # test case summary
npx vitest run --reporter=json                  # Vitest-based repos
```

---

## Related Pages

- [Playwright E2E Testing Guide](Playwright-E2E-Testing-Guide) — browser-level automation workflow
- [QA Dashboard](QA-Dashboard) — current ownership and status across active issues

---
[Saayam Unit Test Inventory Colored.xlsx](https://github.com/user-attachments/files/31610955/Saayam.Unit.Test.Inventory.Colored.xlsx)

*Questions, or something on this page that does not match what you are seeing in your repository? Reach out to the QA guild on our communication channels — corrections are welcome.*

