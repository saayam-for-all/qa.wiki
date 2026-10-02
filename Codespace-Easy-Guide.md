
## Welcome! 👋

**What is Saayam For All?**
Saayam For All is a nonprofit website that connects people who need help (food, shelter, healthcare, education) with volunteers ready to help.

**What does the QA team do?**
QA means **Quality Assurance**. Our job is to check that the website works properly. We find problems *before* real people do. A broken button on our site could mean someone in need can't ask for help, so our work really matters. 💛

**What is this page for?**
This page shows you how to open **Codespace** and use the **Terminal**. You don't need any coding experience. Just follow the steps in order.

> ⚠️ **Follow every step. Don't guess.** If you have any doubt, stop and ask your Lead.

| 🔗 Quick Links | |
|---|---|
| 📁 Our project (QA repo) | 👉 **[[github.com/saayam-for-all/qa](https://github.com/saayam-for-all/qa)](https://github.com/saayam-for-all/qa)** |
| 💻 My Codespaces | 👉 [[github.com/codespaces](https://github.com/codespaces)](https://github.com/codespaces) |
| 🌐 Test website | 👉 [[test-saayam.netlify.app](https://test-saayam.netlify.app/)](https://test-saayam.netlify.app) |

---

## 📖 Simple Words You'll See

| Word | What it means |
|---|---|
| **GitHub** | A website where our project files are kept. |
| **Repo** | A project folder on GitHub. Ours is called **qa**. |
| **Fork** | Your own personal copy of the project. You work on your copy, not the team's. |
| **Codespace** | A ready-made computer that opens **inside your web browser**. Nothing to install on your laptop. |
| **Terminal** | A box at the bottom of Codespace where you paste commands. Think of it as a "do this" box. |
| **Command** | One line of text you paste into the Terminal to make something happen. |

---

## Step 1: Make Your Own Copy (Fork)

You only do this **once**.

1. Open 👉 [[github.com/saayam-for-all/qa](https://github.com/saayam-for-all/qa)](https://github.com/saayam-for-all/qa)
2. Make sure you are **signed in** to GitHub (your picture shows at the top right).
3. Click the **Fork** button near the top right.
4. On the next page, don't change anything. Click the green **Create fork** button.
5. Wait a few seconds. You are now on **your copy**. The top left will say **YOUR-NAME / qa**.

✅ **Check:** Look at the top left of the page. It should show **your name**, not *saayam-for-all*.

---

## Step 2: Open Codespace — Pick ONE Way

> ⚠️ Always open Codespace from **your copy** (YOUR-NAME / qa), **not** from saayam-for-all / qa.

### 🟢 Way 1: The Green Button (easiest, recommended)

1. Open 👉 [[github.com/saayam-for-all/qa](https://github.com/saayam-for-all/qa)](https://github.com/saayam-for-all/qa), then click **Fork** at the top right → you'll land on **your copy** (`github.com/YOUR-NAME/qa`). If you already forked, it takes you to your copy.
2. Click the green **`<> Code`** button.
3. Click the **Codespaces** tab.
4. Click the green **Create codespace on test** button.
5. Wait 1–2 minutes while it loads. ☕

### ⌨️ Way 2: The Comma Key Shortcut

1. Go to your copy: `github.com/YOUR-NAME/qa` (from 👉 [[github.com/saayam-for-all/qa](https://github.com/saayam-for-all/qa)](https://github.com/saayam-for-all/qa) → **Fork**)
2. Click once on an empty part of the page (not inside a box).
3. Press the **`,`** key (comma) on your keyboard.
4. A page opens. Click the green **Create codespace** button.
5. Wait 1–2 minutes. ☕

### 🔗 Way 3: Use a Direct Link

1. Copy this link and change `YOUR-NAME` to your GitHub name:
   ```
   https://codespaces.new/YOUR-NAME/qa
   ```
2. Paste it into your browser's address bar and press **Enter**.
3. Click the green **Create codespace** button.
4. Wait 1–2 minutes. ☕

### 🔵 Way 4: The Dot ( . ) Key — 2 parts

Pressing **`.`** (dot) first opens a **lighter editor** called **github.dev**. It looks like Codespace, but it has **no Terminal yet**. You must do **Part B** to get the Terminal.

**Part A — Open the editor**
1. Go to **your copy**: `github.com/YOUR-NAME/qa` (from 👉 [[github.com/saayam-for-all/qa](https://github.com/saayam-for-all/qa)](https://github.com/saayam-for-all/qa) → **Fork**)
   ⚠️ Check the top left says **YOUR-NAME / qa**, not *saayam-for-all / qa*.
2. Click once on an empty part of the page (not inside a box).
3. Press the **`.`** key (dot) on your keyboard.
4. A new screen opens. The address bar now starts with **`github.dev`**.

**Part B — Switch to Codespace (to get the Terminal)**
5. Click the **☰ menu** (three lines, top left).
6. Click **Terminal** → **New Terminal**.
7. A box pops up asking where to continue. Click **Create New Codespace**.
   (If you already have one, you can pick it from the list instead.)
8. Wait 1–2 minutes. ☕ The page reloads with a **Terminal** at the bottom. ✅

💡 **Other way for Part B:** click the **`><`** icon in the **bottom left corner** → **Continue Working in New Codespace**.

### 🔍 Am I in the right place? Check the address bar

| Address bar shows | Where you are | Terminal? | What to do |
|---|---|---|---|
| `github.dev/YOUR-NAME/qa` | github.dev (light editor) | ❌ No | Do **Part B** of Way 4 |
| `something-random.github.dev` (e.g. `fluffy-space-xyz.github.dev`) | ✅ **Codespace** | ✅ Yes | You're ready! |
| `github.dev/saayam-for-all/qa` | Team's project, not your copy | ❌ No | Close it. Go to **your copy** and start again |

### 🔁 Coming back later?

You don't need to make a new Codespace each time.
Go to 👉 [[github.com/codespaces](https://github.com/codespaces)](https://github.com/codespaces). Your Codespace is listed there. Click it to open it again.

---

## Step 3: Get to Know the Screen

When Codespace opens, you will see 3 main areas:

```
┌──────────────┬─────────────────────────────┐
│              │                             │
│  📁 FILES    │     📝 EDITOR               │
│  (left side) │     (opens a file you       │
│              │      click on)              │
│              │                             │
│              ├─────────────────────────────┤
│              │  ⌨️ TERMINAL (bottom)        │
│              │  $ _                        │
└──────────────┴─────────────────────────────┘
```

| Area | What it does |
|---|---|
| 📁 **Files** (left) | Shows all project folders and files. Click one to open it. |
| 📝 **Editor** (middle) | Where you read and change a file. |
| ⌨️ **Terminal** (bottom) | Where you paste commands. |

**Can't see the Terminal?** Do any one of these:
- Press **`Ctrl`** + **`` ` ``** (the key just above **Tab**), or
- Click the **☰ menu** (top left) → **Terminal** → **New Terminal**

---

## Step 4: How to Use the Terminal

You **don't need to type code**. You only **copy** and **paste**. Follow this every time:

### The 4 Simple Moves

| # | Do this | How |
|---|---|---|
| 1️⃣ | **Copy** the command from this guide | Click the 📋 copy icon at the top right of the grey box |
| 2️⃣ | **Click** inside the Terminal | Click anywhere in the black area at the bottom |
| 3️⃣ | **Paste** | Press **`Ctrl` + `Shift` + `V`** (Mac: **`Cmd` + `V`**), or **right-click → Paste** |
| 4️⃣ | Press **Enter** | Then **wait** |

### ⏳ How do I know it's finished?

- ⏳ **Still working:** text keeps scrolling, or nothing new shows up yet. **Wait.**
- ✅ **Finished:** you see a new line ending in **`$`** with a blinking cursor. Now paste the next command.

```
@your-name ➜ /workspaces/qa (test) $ _     ← ready for the next command
```

> 💡 **Paste only ONE command at a time.** Wait for the **`$`** before pasting the next one.

### 🙋 Handy Tips

| If this happens… | Do this |
|---|---|
| Normal **Ctrl + V** doesn't paste | Use **Ctrl + Shift + V**, or **right-click → Paste** |
| Terminal is stuck and nothing happens | Press **`Ctrl` + `C`** to stop it, then try again |
| Screen is too full | Type `clear` and press **Enter** |
| Terminal froze after pasting | Click the **+** icon on the Terminal's top bar to open a new one |
| You closed the Terminal | Press **Ctrl + `** to open it again |
| It asks a question (Y/n) | Type **`y`** and press **Enter** |

---

## Step 5: Your First Setup (only once)

Do this **one time** when you make a new Codespace.

Before you start, change **`YOUR-NAME`** to your GitHub name in the first line. Then paste each line **one by one**, waiting for **`$`** each time:

**1. Link to your copy:**
```bash
git remote set-url origin https://github.com/YOUR-NAME/qa.git
```

**2. Link to the team's project:**
```bash
git remote add upstream https://github.com/saayam-for-all/qa.git
```

**3. Get the latest files from the team:**
```bash
git fetch upstream
```
```bash
git checkout test
```
```bash
git pull upstream test
```

**4. Install the tools (takes 2–5 minutes ☕):**
```bash
npm install
```
```bash
npx playwright install --with-deps chromium firefox webkit
```

✅ **Check it worked:**
```bash
npx playwright --version
```
If you see something like **`Version 1.xx.x`**, you're ready! 🎉

---

## Step 6: Every Time You Start a New Task

Paste these in order:

**1. Get the newest files:**
```bash
git checkout test
```
```bash
git pull upstream test
```

**2. Make a fresh workspace for your task** (change `about-page` to your page name):
```bash
git checkout -b feature/about-page-tests
```

Now go to the **Playwright Beginner Guide** wiki page and continue from **Step 7: Write Your Test**.

---

## Step 7: Before You Close Codespace ⚠️

**Always save your work to GitHub first**, or it can be lost.
Follow **Step 11: Push Your Work** in the Playwright Beginner Guide.

To stop Codespace when you're done:
- Go to 👉 [[github.com/codespaces](https://github.com/codespaces)](https://github.com/codespaces)
- Click **⋯** next to your Codespace → **Stop codespace**

> 💡 Free accounts get limited Codespace hours each month. Stopping it when you're done saves your hours.

---

## 🆘 Stuck?

| Problem | Fix |
|---|---|
| I don't see a **Fork** button | Make sure you're signed in to GitHub |
| I don't see **Codespaces** under the green Code button | Make sure you're on **your copy** (YOUR-NAME / qa) |
| There's no Terminal | You're probably in **github.dev** (dot key). Do **Part B** of Way 4 |
| Paste isn't working | Use **Ctrl + Shift + V** or **right-click → Paste** |
| Something says **error** in red | Copy the red text and send it to your Lead |
| Codespace is taking forever | Wait up to 5 minutes, then refresh the page |

**Still stuck? Stop and ask your Lead.** Asking is always okay. 😊