# Saayam QA Guide: Unit Testing

Welcome to the Saayam unit testing guide. This document delineates the concept of unit testing, its organization across our repositories, and the manner in which we monitor testing health as a team.

At Saayam, the responsibility for quality assurance is not vested in a single individual. Engineers are tasked with writing the tests, while the Quality Assurance team monitors the coverage. Additionally, product and design teams rely on the outcomes to make informed decisions regarding what is safe to deploy. This guide has been crafted to ensure that all project stakeholders, regardless of their technical expertise, can engage effectively.

Please review the section pertinent to your role prior to making contributions.

---

## The Division of Responsibilities

- **Engineers** — Write and maintain unit tests alongside the code they ship. A feature is not complete without them.
- **QA** — Maintains the Unit Test Inventory, monitors pass rates and coverage trends, and raises the alarm when a repository drifts.
- **Product / Tech Leads** — Define acceptance criteria clearly enough that they can actually be tested.

---

## What is a Unit Test?

Think about baking a layered cake. Before assembling and icing it, you taste the individual components: is the sugar actually sugar and not salt? Did the sponge rise?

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

We maintain a central **Unit Test Inventory** as a Google Sheet, linked from the QA section of this wiki. It tracks the same metrics for every repository so we can see health at a glance and by layer.

| Metric | What it tells us |
|---|---|
| **QA Owner** | Who is accountable for keeping this repository's row current. A blank owner means nobody is watching that repo. |
| **Testable?** | Whether unit tests are expected here at all. `database` is *Not yet* (pgTAP not adopted); `devsecops` is *N/A* (pipeline config, not unit-testable). |
| **Test Files** | How many test files exist in the repository. |
| **Test Cases** | Individual scenarios being checked. One email validator might have two — accepts a valid address, rejects an invalid one. |
| **Passing / Failing / Skipped** | Results from the most recent automated run. A growing "skipped" count usually means a test was disabled instead of fixed. |
| **Pass Rate** | Percentage passing. Target is at or near 100%. A falling pass rate means something merged that should not have. |
| **Line Coverage %** | How much application code the tests actually exercise. At 80%, roughly 8 lines in 10 are checked automatically. |
| **Date Counted** | When the row was last refreshed. A stale date makes every other number on that row unreliable. |

The sheet has three tabs: **Inventory** (one row per repository), **How To Count** (the exact command per stack), and **Summary** (rollup by layer).

### How to update it

1. Run the commands for your stack from the *Running and Counting Tests* section below.
2. Fill in **only the yellow cells** on the Inventory tab. Everything else is calculated — overwriting a white cell breaks the rollup.
3. Update **Date Counted** on the row you touched.

> **Immediate Action:** If a repository's pass rate drops below 100% or coverage falls between inventory updates, raise it with the QA guild before the next release cut. Do not disable a failing test to restore a green build.

**A caution on coverage.** Coverage is a signal, not a target. A repository at 90% coverage with shallow assertions can still miss real bugs, while 60% coverage on the highest-risk logic may be genuinely healthier. Read the number alongside what is actually being asserted.

Note that the org-wide coverage figure on the Summary tab is a **case-weighted average**, not a plain average of the percentages — a repo with 500 tests moves it more than one with 5.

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

### 4. Quick estimates — any repository

```bash
# rough case count, no test run needed
grep -r '@Test\|it(\|test(\|def test_' --include='*.java' --include='*.js*' --include='*.py' . | wc -l
```

Org-wide, without cloning anything, GitHub code search works:
`org:saayam-for-all path:src/test/java extension:java`

Treat both as estimates for spotting gaps, not as inventory figures.

---

## Writing Tests: Stack by Stack

Copy-pasteable starting points. Each shows a plain test and a mocked dependency for that stack.

### Java / Spring Boot — `request`, `volunteer`

JUnit 5 for the test, Mockito for the mock. Test files end in `*Test.java` and live in `src/test/java/` mirroring the package path of the class under test.

```java
package com.saayam.request.service;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class RequestServiceTest {

    @Mock  private RequestRepository repository;   // the DB is mocked, never called
    @InjectMocks private RequestService service;

    @Test
    void returnsRequestWhenIdExists() {
        when(repository.findById(1L))
            .thenReturn(Optional.of(new Request(1L, "Food assistance")));

        Request result = service.getById(1L);

        assertEquals("Food assistance", result.getCategory());
        verify(repository).findById(1L);
    }

    @Test
    void throwsWhenIdMissing() {
        when(repository.findById(99L)).thenReturn(Optional.empty());
        assertThrows(RequestNotFoundException.class, () -> service.getById(99L));
    }
}
```

Use `@ExtendWith(MockitoExtension.class)`, not `@SpringBootTest`. The latter boots the whole application context and hits a real datasource — that is an integration test, and it belongs in a separate suite.

### React — `webapp`, `mobileapp`

Jest or Vitest with React Testing Library. Test files sit beside the component as `*.test.jsx`, or in `__tests__/`.

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import RequestCard from './RequestCard';

test('shows the category and fires onSelect when clicked', async () => {
  const onSelect = jest.fn();                    // vi.fn() under Vitest
  render(<RequestCard category="Food assistance" onSelect={onSelect} />);

  expect(screen.getByText('Food assistance')).toBeInTheDocument();

  await userEvent.click(screen.getByRole('button', { name: /select/i }));
  expect(onSelect).toHaveBeenCalledTimes(1);
});
```

Query by role and visible text, not by CSS class or test id. A test that breaks when someone renames a class is noise; a test that breaks when a button loses its accessible name has found a real bug.

### Python — `spatial`, `communications`, `data`, `ai`

pytest with `unittest.mock`. Files are `test_*.py` under `tests/`.

```python
from unittest.mock import patch
from communications.notifier import send_welcome

@patch("communications.notifier.email_client")   # patch where it is USED
def test_sends_welcome_email(mock_client):
    mock_client.send.return_value = {"status": "queued"}

    result = send_welcome("volunteer@example.org")

    assert result["status"] == "queued"
    mock_client.send.assert_called_once()
```

The commonest Python mocking mistake: patching where the dependency is *defined* rather than where it is *imported*. Patch `communications.notifier.email_client`, not `email_client.client`.

---

## Mocking External Dependencies

**Never hit a live database, Firebase, or third-party API in a unit test.** Use Mockito, Jest/Vitest mocks, or MSW to isolate the unit.

This is not a style preference. A test that reaches the network is slow, fails when someone else's service has an outage, and can write real data — which on a platform handling aid requests means real records for people who do not exist.

| Stack | Tool | Mock what |
|---|---|---|
| Java | Mockito `@Mock` | Repositories, REST clients, `RestTemplate` / `WebClient` |
| React | `jest.mock()` / `vi.mock()`, or **MSW** for HTTP | API modules, Firebase SDK, fetch calls |
| Python | `unittest.mock.patch`, `pytest` fixtures | DB sessions, boto3 clients, HTTP libraries |

For React components that fetch, prefer MSW over mocking `fetch` directly — it intercepts at the network layer, so the component's real data-fetching code still runs:

```js
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get('/api/requests', () =>
    HttpResponse.json([{ id: 1, category: 'Food assistance' }])
  )
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

> **Rule of thumb:** if unplugging your network would break the test, it is not a unit test.

---

## Quality Gates and Definition of Done

> **A pull request is not ready for review until all of the following are true.**
>
> 1. **New code ships with tests.** Any new function, endpoint, or component includes unit tests covering its main path and at least one failure case.
> 2. **Coverage does not go backwards.** The branch must not lower the repository's line coverage. Target for repositories under active development is **75%+**.
> 3. **CI is green.** The full unit test suite runs and passes in GitHub Actions before a reviewer approves.
> 4. **No disabled tests.** Do not `@Disabled`, `.skip`, or `xit` a failing test to get a green build. If a test must be skipped, the PR description says why and links an issue.
> 5. **Bug fixes include a regression test** — one that fails on the old code and passes on the new.

**On the 75% figure.** Most Saayam repositories are starting near zero, so enforcing 75% as a hard CI gate today would block every PR. The workable sequence is: turn coverage reporting on first so the number is visible, set each repository's gate at its current level to stop backsliding, then raise it as the suite grows. Agree the starting number per repository with the QA guild rather than applying 75% across the board on day one.

---

## Gotchas and FAQ

**How do I name test files?**
Follow the convention already in the repository — `*Test.java` for Java, `*.test.jsx` or `__tests__/` for React, `test_*.py` for Python. These are what the counting commands and CI globs match. A file named `RequestTests.java` (plural) is silently skipped by Surefire.

**How do I test asynchronous code?**
Always await or resolve — never use a `setTimeout` to "wait" for something. In React, `await userEvent.click(...)` and `await screen.findByText(...)` handle this. In Python, use `pytest-asyncio` with `@pytest.mark.asyncio`. In Java, avoid `Thread.sleep`; use Awaitility or test the synchronous unit underneath.

**A test passes locally but fails in CI. Why?**
Usually one of three things: a dependency on local time or timezone, a test that relies on another test having run first, or a real network call that your machine can reach and the runner cannot. Run your suite in a random order to catch the second — `pytest -p no:randomly --random-order`, or Jest's `--randomize`.

**What do I do with a flaky test?**
Do not delete it and do not add a retry. A flaky test is usually reporting a real race condition in the code. Open an issue, mark it skipped with a link to that issue, and treat it as a bug — not as test debt.

**Should I test private methods?**
No. Test the public behaviour that calls them. If a private method is complex enough to need its own test, that is a signal it should be its own class or module.

**How much should one test cover?**
One behaviour. If you need the word "and" to describe what a test checks, it is probably two tests.

---

## Related Pages

- [Playwright E2E Testing Guide](Playwright-E2E-Testing-Guide) — browser-level automation workflow
- [QA Dashboard](QA-Dashboard) — current ownership and status across active issues

---

*Questions, or something on this page that does not match what you are seeing in your repository? Reach out to the QA guild on our communication channels — corrections are welcome.*
