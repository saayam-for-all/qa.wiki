# Saayam QA Runbook: Playwright E2E Testing

Welcome to the official QA Runbook for Saayam's Playwright E2E testing workflow. This guide covers how automation gets written, run, reported, and shipped in the `qa` repository — so any volunteer can pick this up and follow the same process.

Please review this guide to understand your responsibilities in this workflow.

## The Division of Responsibilities

To keep the QA pipeline moving efficiently, responsibilities are divided clearly.

- **The "What to Test" (Product/Tech Lead):** Responsible for defining feature scope and acceptance criteria on GitHub issues before QA picks them up.
- **The "How to Test" (QA):** Responsible for writing Playwright tests, running them across browsers, documenting results, and filing bugs with clear impact descriptions.
- **The "Fix" (Engineers):** Responsible for triaging filed bugs, assigning priority (P0/P1/P2), and implementing fixes. QA does not fix app code.

## Workflow Diagram

```mermaid
flowchart TD
    A[Issue assigned to QA] --> B[Fork qa repo + open Codespace]
    B --> C[Write Playwright test - tests/feature.spec.js]
    C --> D[Run across 6 browsers]
    D --> E{All pass?}
    E -->|Yes| F[Generate HTML + QA report]
    E -->|No| G[Group failures by root cause]
    G --> H{Test bug or App bug?}
    H -->|Test bug| C
    H -->|App bug| I[File bug issue in webapp repo]
    F --> J[Commit + push to fork]
    I --> J
    J --> K[Open PR into qa repo, base: dev]
    K --> L[Tag reviewer, update QA_tracker board]
    L --> M{Reviewed?}
    M -->|Changes requested| C
    M -->|Approved| N[Merge]
```

## The Task Lifecycle: Start to Finish

1. **Ideation & Assignment (Tech Lead):** An issue is created with scope defined. QA is assigned or picks it up from the backlog.
2. **Environment Setup (QA):** Fork `saayam-for-all/qa`, open a Codespace, confirm the remote points at your fork — not upstream.
3. **Test Writing (QA):** Write the `.spec.js` file under `tests/`, covering page load, content visibility, navigation, console errors, broken images, and mobile responsiveness.
4. **Execution (QA):** Run across all 6 browser/device configurations. **Rule:** if the same test case fails identically across all browsers, that's one root cause — not six.
5. **Triage (QA):** Every failure gets sorted into exactly one bucket — **Test Fix** (fix it yourself) or **Bug** (file it, don't fix app code).
6. **Reporting (QA):** Generate the native Playwright HTML report + a written QA report with the pass/fail matrix.
7. **Bug Filing (QA):** File confirmed bugs as individual issues in `webapp`, with steps to reproduce, environment, and impact — **no severity label**, that's dev/lead's call at triage.
8. **Shipping (QA):** Commit, push to your fork, open a PR into `qa` with base `dev`, reference the issue (`Closes #NN`).
9. **Review (Team):** Reviewer checks the PR. QA_tracker board updated to reflect status.

## 1. One-Time Environment Setup

**Immediate Action:** Fork the repo and confirm your Codespace is pointed at your fork, not upstream.

```bash
git remote -v
# if it shows saayam-for-all/qa instead of your fork:
git remote set-url origin https://github.com/YOUR_USERNAME/qa.git
```

**The "Why":** Codespaces sometimes default to the upstream repo. Pushing there will always 403 — you don't have write access, and you shouldn't need it.

## 2. Test Environment

| Item | Detail |
|---|---|
| Language | JavaScript |
| Framework | Playwright Test (`@playwright/test`) |
| Runner | GitHub Codespaces |
| Target | `https://test-saayam.netlify.app` |
| Browsers | Chromium, Firefox, WebKit — desktop + mobile emulation (6 configs) |

```bash
npm install
npm install -D @playwright/test
npx playwright install --with-deps chromium firefox webkit
```

`playwright.config.cjs` (use `.cjs`, not `.js` — webapp's `package.json` sets `"type": "module"`, which conflicts with `require()`):

```javascript
const { defineConfig, devices } = require('@playwright/test');

module.exports = defineConfig({
  testDir: './tests',
  fullyParallel: true,
  retries: 1,
  reporter: 'list',
  use: {
    baseURL: 'https://test-saayam.netlify.app',
    trace: 'on-first-retry',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'mobile-chrome', use: { ...devices['Pixel 5'] } },
    { name: 'mobile-safari', use: { ...devices['iPhone 13'] } },
    { name: 'mobile-firefox', use: { ...devices['Desktop Firefox'], viewport: { width: 393, height: 851 } } },
  ],
});
```

## 3. Writing Tests

**The Rule:** One test file per issue, named for the feature. Always use relative paths (`page.goto("/some-path")`) — never a hardcoded Codespaces URL or `localhost`, since those break the moment the session ends.

```javascript
import { test, expect } from "@playwright/test";

test.describe("Feature Name (#issueNumber)", () => {
  test("what it should do", async ({ page }) => {
    await page.goto("/some-path");
    await expect(page.getByRole("heading", { name: "Expected Heading" })).toBeVisible();
  });
});
```

**Standard coverage checklist per page:**
- Page loads, correct URL/breadcrumb
- Key headings and content visible
- Buttons/links work and navigate correctly
- No console errors on load
- No broken images
- No placeholder/leaked text (`undefined`, `null`, `NaN`, `[object Object]`)
- Responsive on mobile viewport

## 4. Running & Reporting

```bash
npx playwright test tests/your-file.spec.js
npx playwright test tests/your-file.spec.js --reporter=html
mv playwright-report playwright-report-YOURISSUE
```

Download from Codespaces: right-click the report folder in the file explorer → **Download** (auto-zips, no manual zip step needed).

## 5. Bug Triage Rule

**Test Fix vs. Bug — pick one, always:**

- **Test Fix:** bad selector, hardcoded URL, ambiguous locator → fix it yourself, not a bug report.
- **Bug:** the app is actually behaving incorrectly → file it in `webapp`, describe impact only. **QA does not assign P0/P1/P2** — that's decided at dev triage.

## 6. Shipping Your Work

```bash
unset GITHUB_TOKEN
gh auth login
gh auth setup-git
git checkout -b feature/your-feature-name
git add tests/your-file.spec.js playwright.config.cjs
git commit -m "test: add Playwright E2E tests for #issueNumber"
git push -u origin feature/your-feature-name
```

Open the PR with base `dev`, reference `Closes #NN`, tag co-assignees.

> ⚠️ **The "Why":** if `GITHUB_TOKEN` isn't unset before `gh auth login`, the login silently fails to apply and pushes 403 even though you're "logged in." Always unset it first in a fresh Codespace.

## 7. Common Pitfalls

| Problem | Fix |
|---|---|
| `git push` returns 403 | `unset GITHUB_TOKEN` → `gh auth login` → `gh auth setup-git` |
| `Cannot find module '@playwright/test'` | Wrong repo/folder, or deps never installed here — check `pwd` and `git remote -v` |
| `require is not defined in ES module scope` | Rename config to `.cjs` |
| `getByText('Home')` matches 2+ elements | Scope the locator: `page.getByLabel("breadcrumb").getByText("Home")` |
| Terminal freezes on paste | `bind 'set enable-bracketed-paste off'`, or open a fresh terminal tab |
| Codespace closed / work lost | Always push before ending a session — uncommitted work doesn't survive a container reset |

---

_Maintained by: Nirupama Vadapalli, QA Lead — Saayam For All_
_Repository: `saayam-for-all/qa`_
