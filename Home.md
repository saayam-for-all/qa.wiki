
## Welcome to QA Automation! 👋

**Saayam For All** is a nonprofit platform that connects people who need help (food, shelter, healthcare, education) with volunteers ready to step in.

To keep everything running smoothly, we use **Playwright**. Think of Playwright as a helpful digital assistant that opens a web browser, clicks buttons, types text, and checks that pages load properly just like a real user would.

### 💛 Why Your Work Matters

If a button stops working on our website, someone in need might not be able to ask for help. Playwright automatically checks every page across different web browsers and mobile screen sizes before updates go live, keeping the platform reliable for everyone.

### 🛠️ What You'll Be Doing

1. **Write** simple tests for a specific webpage.
2. **Run** the tests to see if the page behaves as expected.
3. **Report** bugs if anything looks broken or out of place.

**Zero experience? ** No problem.** Follow these steps **in order** your very first task will take about **2 hours**. Let's dive in! 🚀

> ⚠️ **Follow every step. ** Don't guess.** Any doubt → stop and ask your Lead.

| What | Where |
|---|---|
| 📌 All Pull Requests go to | [[saayam-for-all/qa](https://github.com/saayam-for-all/qa)](https://github.com/saayam-for-all/qa) → branch **`test`** |
| 🌐 Test website | [[test-saayam.netlify.app](https://test-saayam.netlify.app/)](https://test-saayam.netlify.app) (never test on the live site) |
| 📝 Your tasks | [[QA Issues](https://github.com/saayam-for-all/qa/issues)](https://github.com/saayam-for-all/qa/issues) |

---

## 🔁 How It Works (the big picture)

```
Your branch ──PR──▶ test ──▶ ⚙️ Auto Check runs tests ──▶ ✅ Lead merges
```

- You only ever send PRs to **`test`**. Nothing else.
- **Auto Check** = GitHub runs your tests by itself and shows ✅ green (pass) or ❌ red (fail) on your PR.
- The Lead merges when the Auto Check is green.

---

## Step 1: Try the App

1. Open [[test-saayam.netlify.app](https://test-saayam.netlify.app/)]
2. Create an account
3. Submit a test help request
4. Click every menu and page

---

## Step 2: Get Your Task

1. Open [[QA Issues](https://github.com/saayam-for-all/qa/issues)](https://github.com/saayam-for-all/qa/issues)
2. Find the issue **assigned to you**
3. Write down the issue number (example: `#42`)

---

## Step 3: Fork the Repo

1. Open [[github.com/saayam-for-all/qa](https://github.com/saayam-for-all/qa)](https://github.com/saayam-for-all/qa)
2. Click **Fork** (top right) → **Create fork**

---

## Step 4: Open Codespace

1. Go to **your fork**: `github.com/YOUR_USERNAME/qa`
2. Click green **`<> Code`** → **Codespaces** → **Create codespace on test**
3. Wait 1–2 minutes. The terminal is at the bottom.

---

## Step 5: Setup (copy → paste → Enter)

Replace `YOUR_USERNAME` with your GitHub name. Run each line one by one:

```bash
git remote set-url origin https://github.com/YOUR_USERNAME/qa.git
git remote add upstream https://github.com/saayam-for-all/qa.git
git fetch upstream
git checkout test
git pull upstream test
npm install
npx playwright install --with-deps chromium firefox webkit
```

---

## Step 6: Make Your Branch

Always make a **new branch** for each task:

```bash
git checkout -b feature/about-page-tests
```

(Change `about-page` to your page name.)

---

## Step 7: Write Your Test

1. Open the `tests` folder on the left
2. Right-click → **New File** → name it after your page, like `about-page.spec.js`
3. Paste this and change the **2 lines marked ←**:

```javascript
const { test, expect } = require('@playwright/test');

const PAGE = '/about';        // ← your page
const HEADING = 'About Us';   // ← main heading on that page

test.describe('Page check', () => {
  test.beforeEach(async ({ page }) => { await page.goto(PAGE); });

  test('page opens', async ({ page }) => {
    await expect(page).toHaveURL(new RegExp(PAGE));
  });

  test('heading is visible', async ({ page }) => {
    await expect(page.getByRole('heading', { name: HEADING })).toBeVisible();
  });

  test('no broken images', async ({ page }) => {
    await page.waitForLoadState('networkidle');
    for (const img of await page.locator('img').all()) {
      expect(await img.evaluate(e => e.naturalWidth > 0)).toBe(true);
    }
  });

  test('no undefined / null / NaN text', async ({ page }) => {
    const text = await page.locator('body').innerText();
    expect(text).not.toMatch(/\bundefined\b|\bnull\b|\bNaN\b/);
  });
});
```

✅ **Rule:** Always use `/about`, never a full website link.
💡 **Click a button:** `await page.getByRole('button', { name: 'Submit' }).click();`
💡 **Type in a box:** `await page.getByLabel('Email').fill('test@example.com');`

---

## Step 8: Run the Test

```bash
npx playwright test tests/about-page.spec.js
```

It runs on **6 browsers**: Chrome, Firefox, Safari desktop and mobile.

---

## Step 9: Check Failures

For each failure, open the page yourself and try it:

| What you see | What to do |
|---|---|
| Page works fine for you | Your test is wrong → fix your test |
| Page is really broken | It's a bug → report it (Step 10) |

Same error on all 6 browsers = **one bug**, not six.

---

## Step 10: Report a Bug

Create a new issue and fill in:

```
Page:
Steps:
Expected:
Actual:
Browsers:
Screenshot:
```

- ❌ Don't add P0 / P1 / P2
- 🔒 Security problem? **Don't post it.** Tell your Lead privately.

---

## Step 11: Push Your Work

```bash
unset GITHUB_TOKEN
gh auth login
gh auth setup-git
git add tests/about-page.spec.js
git commit -m "test: add Playwright tests for #42"
git push -u origin feature/about-page-tests
```

For `gh auth login`, choose: **GitHub.com → HTTPS → Yes → Login with a web browser**.

⚠️ Always push **before** closing Codespace or your work is lost.

---

## Step 12: Open a Pull Request

**FROM:** your fork → your branch
**TO:** `saayam-for-all/qa` → **`test`**

### Easy way
1. Open your fork: `github.com/YOUR_USERNAME/qa`
2. Click green **Compare & pull request**

### If you don't see that button
1. Open [[github.com/saayam-for-all/qa/compare](https://github.com/saayam-for-all/qa/compare)](https://github.com/saayam-for-all/qa/compare)
2. Click **compare across forks**
3. Set the 4 boxes:

| Box | Choose |
|---|---|
| base repository | `saayam-for-all/qa` |
| base | `test` |
| head repository | `YOUR_USERNAME/qa` |
| compare | your branch |

### Fill in the PR
- **Title:** `test: add Playwright tests for #42`
- **Description:**
  ```
  Closes #42

  What I tested:
  - Page opens
  - Heading visible
  - No broken images
  - No undefined/null / NaN text

  Bugs found: (link or "None")
  ```
- Click **Create pull request**

---

## Step 13: After the PR

- ⚙️ The Auto Check runs your tests automatically (see the **Checks** box at the bottom of your PR)
- ❌ **Red?** Fix your file, then:
  ```bash
  git add tests/about-page.spec.js
  git commit -m "fix: update tests"
  git push
  ```
  The PR updates by itself. **Don't open a new PR. ****
- ✅ **Green?** Share the PR link with your Lead. The Lead merges it.

🎉 **Done!**

---

## 🆘 Stuck? Quick Fixes

| Problem | Fix |
|---|---|
| `403 Forbidden` on push | Redo Step 5 (remotes) + Step 11 (login) |
| `require is not defined` | Config must be named `playwright.config.cjs` |
| "resolved to 2 elements" | Be more specific add `{ exact: true }` |
| Timeout | Check the button/text name on the real page |
| "There isn't anything to compare" | Use **compare across forks**, pick your fork + your branch |
| PR shows files you didn't change | Base must be **`test`** |
| Terminal stuck on paste | Open a new terminal tab (**+**) |

**Still stuck? ** Stop and ask your Lead. **** Asking is always okay. **

---

## ✅ Before You Submit

- [ ] One `.spec.js` file in `tests/.`
- [ ] Only `/page` paths, no full links
- [ ] Ran on all 6 browsers
- [ ] Bugs reported (only once each)
- [ ] PR goes to **`test`**
- [ ] PR says `Closes #NN.`

---

# 🔒 For Leads Only One-Time Setup

Do this once. After that, your only job is merging green PRs.

### 1. Make `test` the default branch
**Settings → General → Default branch → ⇄ → `test` → Update**

### 2. Protect `test`
**Settings → Rules → Rulesets → New branch ruleset**
- Name: `protect-test` · Enforcement: **Active**
- Bypass list: **leads only**
- Target: include pattern `test.`
- Tick: **Restrict deletions**, **Block force pushes**, **Require a pull request**, **Require status checks → `playwright`**
- **Create**

### 3. Remove `dev`
- Copy `LICENSE` into `test` if it isn't there
- **Branches → `dev` → 🗑️ Delete**

### 4. Add the Auto Check
Create `.github/workflows/pr-check.yml` on `test`:

```yaml
name: PR Check
on:
  pull_request:
    branches: [test]
jobs:
  playwright:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: |
          npm ci || npm install
          npx playwright install --with-deps chromium firefox webkit
      - name: Block wrong files
        run: |
          BAD=$(git diff --name-only origin/test...HEAD | grep -E 'node_modules|playwright-report|test-results' || true)
          if [ -n "$BAD" ]; then echo "Remove: $BAD"; exit 1; fi
      - name: Run changed tests
        run: |
          FILES=$(git diff --name-only origin/test...HEAD -- 'tests/*.spec.js' | tr '\n' ' ')
          if [ -n "$FILES" ]; then npx playwright test $FILES --reporter=html; fi
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: playwright-report, path: playwright-report/ }
```

### 5. Weekly (5 minutes)
- Open [[Pull requests](https://github.com/saayam-for-all/qa/pulls)](https://github.com/saayam-for-all/qa/pulls)
- Auto Check ✅ green → **Squash and merge**
- Spot-check one random PR for quality