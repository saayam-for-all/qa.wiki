**QA At Saayam For All**

## **About the Platform**
Saayam For All is a 501(c)(3) nonprofit building an "Uber for Help" platform—a web and mobile application that connects individuals in need with volunteers and organizations assisting with food, shelter, healthcare, education, and more.

| Resource | Link | Description |
| :--- | :--- | :--- |
| **Test App** | [test-saayam.netlify.app](https://test-saayam.netlify.app/) | Latest features for testing |
| **Production App** | [saayam.netlify.app](https://saayam.netlify.app/) | Live production environment |
| **GitHub Repository** | [github.com/saayam-for-all](https://github.com/saayam-for-all/) | Source code and project files |
| **GitHub Repository** | [github.com/saayam-for-all](https://github.com/saayam-for-all/) | Source code and project files |
### 💡 **Getting Started**
Before touching any code or testing, please take these initial steps:
1. Go to [test-saayam.netlify.app](https://test-saayam.netlify.app/).
2. Create an account.
3. Submit a test help request and explore the available categories. 

Understanding the product from a user's perspective is the first step to effective testing.

---

## Why QA Matters Here
Saayam For All is an open-source platform connecting people who need help with volunteers ready to give it. Because a real person on the other end may be in genuine need, a broken request form is never just a cosmetic bug—it represents someone who might not receive help when it matters most. That is the critical issue our QA process exists to prevent.

---

## About This Guide
This page outlines what our QA team does, how we execute our testing processes, and how quality decisions are made. It is designed to be accessible to everyone on the team—**no prior background in testing is required** to follow or contribute to our quality practices.

**💡 Getting Started**

1. Before touching any code or testing, please take these initial steps:

1. Go to [test-saayam.netlify.app](https://test-saayam.netlify.app/).

1. Create an account.

1. Submit a test help request and explore the available categories.

1. Understanding the product from a user's perspective is the first step to effective testing.

**Why QA Matters Here**

Saayam For All is an open-source platform connecting people who need help with volunteers ready to give it. Because a real person on the other end may be in genuine need, a broken request form is never just a cosmetic bug—it represents someone who might not receive help when it matters most. That is the critical issue our QA process exists to prevent.

**About This Guide**
This page outlines what our QA team does, how we execute our testing processes, and how quality decisions are made. It is designed to be accessible to everyone on the team—no prior background in testing is required to follow or contribute to our quality practices.

---

## **What QA Testing Is**

Quality Assurance is the practice of verifying that software behaves as intended **before** users encounter it. It is not just clicking around looking for bugs. It covers:

- **Prevention** — reviewing requirements and designs before code is written, so ambiguity is caught early.
- **Verification** — checking that each feature does what it was specified to do.
- **Validation** — checking that the feature actually solves the user's real problem.
- **Regression protection** — making sure new work does not break what already worked.

A defect caught at the requirements stage costs a fraction of one caught in production. That principle — **shift left** — drives most of how we operate.

---

##** Who We Are**

| Role | Who | What they own |
|---|---|---|
| **Project Manager** | Pallavi Sonawane, Nirupama Vadapalli | Scope, milestones, cross-team alignment |
| **TPM / QA Lead** | Nirupama Vadapalli, Sriharsha Kotamarthi | Test strategy, bug triage, Go/No-Go calls, backlog health |
| **Manual QA Tester** | QA team | Test case design, edge cases, functional / smoke/regression across the device matrix |
| **Automation Engineer (SDET)** | QA team | Playwright suites in the QA repo, run via GitHub Actions |

**### Who to contact**
| Area | Contact | Channel |
| :--- | :--- | :--- |
| Test strategy & bug triage | Nirupama Vadapalli, Sriharsha Kotamarthi | Tag the GitHub issue, or QA WhatsApp |
| Requirements & scope | Pallavi Sonawane, Nirupama Vadapalli | QA WhatsApp |
| **Security findings** | Leads only | **Private channel — never GitHub or WhatsApp** |
| Escalation | Rao Bhethanabotla (Org Lead / Scrum) | Escalation only — if no reply from Leads or PM within 48 hours |
| Offer letters | Sharanya Gowda | WhatsApp |
| Access issues | Access Hub | [Google Form](#) |


**> **Security rule:**** if you are unsure whether something counts as a security issue, treat it as one. Report privately first; we can always downgrade it later.

###** Links**

- **QA repository:** https://github.com/saayam-for-all/qa
- **Test environment:** https://test-saayam.netlify.app/
- **Browser & device matrix:** Chrome, Firefox, Safari — desktop and mobile
- **Team meeting:** Fridays, 11:30 AM

---

**## How a Defect Moves**

```mermaid
flowchart LR
    A([Issue assigned]) --> B[Review<br/>requirements]
    B --> C[Write<br/>test cases]
    C --> D[Execute<br/>on matrix]
    D --> E{Defect<br/>found?}

    E -->|Yes| F[File: steps,<br/>logs, severity]
    F --> G[Triage sets<br/>P0–P3]
    G --> H[Fix + retest]
    H --> E

    E -->|No| J[Automate<br/>stable paths]
    J --> K([Sign-off])

    style A fill:#e2e8f0,stroke:#94a3b8,color:#0f172a
    style K fill:#0f766e,stroke:#0f766e,color:#fff
    style E fill:#fef3c7,stroke:#d97706,color:#0f172a
```

**Severity vs. Priority.** If requirements are unclear at any point, ask the PM or BA before writing test cases—never guess the intent. Updating the QA Dashboard is a prerequisite for sign-off, not a separate step.

---

**## What We Test**

Every issue is assessed against each category below, regardless of whether all apply.

| Category | Type | What it checks |
| :--- | :--- | :--- |
| **Functional** | Unit | Individual functions. Developer-owned; QA reviews coverage gaps. |
| | Integration | Seams between frontend, backend, and third-party services. |
| | Interface / API | Status codes, payload shape, auth, error handling. |
| | System | The full build on the test environment before each release. |
| | Smoke | Quick first pass on every deploy. If it fails, testing stops. |
| | Sanity | Focused re-check after a fix, before the defect is closed. |
| | Regression | Did new work break old work? Automated where stable, manual where the screen is still changing. |
| | Acceptance | The core journey, walked as a real requester and as a real volunteer. |
| **Non-functional** | Compatibility | Chrome, Firefox, Safari — desktop and mobile. Every issue, every time. |
| | Accessibility | Keyboard navigation, focus order, ARIA roles, colour contrast, screen reader pass. |
| | Usability | Can someone complete the core journey with no guidance or prior knowledge? |
| | Responsive / UI | Overflow, tap target size, readability at mobile widths. |
| | Performance | Page load, time to interactive, API latency. |
| | Load | Realistic requester and volunteer traffic against core endpoints. |
| | Stress | Does it degrade gracefully under pressure, or fall over entirely? |
| | Volume | Long request lists, bulk records, deep histories. |
| | Reliability | Sustained sessions without state loss or silent logout. |
| | Localisation | Copy accuracy; date, number, and name formatting. |

###** Security**

**Findings go to a lead privately** — never into a public issue or pull request.

**Execution methods:** black box, white box, grey box · manual and automated.

## **How We Work**

QA at Saayam runs downstream of development. When a feature is coded and ready for release, it is logged in the QA repository, and the PM assigns it to a tester. That tester reads the BRD, the existing test cases, and the known issues for the area before executing anything. Work moves through Scrum sprints, tracked on a Kanban-style board spanning all Saayam repositories.
1. **Start from the BRD, not the screen.** Read the requirement, existing test cases, and known issues before you test. If the BRD is unclear or missing, ask the PM or BA — never infer intent from the UI.
2. **Test the matrix, not your machine.** A desktop Chrome pass is not a pass.
3. **Report severity, not priority.** Describe impact and blast radius; the P-number is set by devs and leads at triage.
4. **Automate stable paths only.** Brittle tests against churning screens erode trust faster than no suite at all.
5. **Escalate security privately.** Always — never in a public issue or pull request.
6. **Document in the wiki or a commentable Google Doc.** Not in circulated Office attachments.
7. **Keep the board current.** An issue's state on the Kanban board is the single source of truth for its status.
---

## **Release Go / No-Go**

```mermaid
flowchart LR
    S([Build ready]) --> A{P0 / P1<br/>on core?}
    A -->|No| B{Smoke<br/>passing?}
    B -->|Yes| C{Matrix<br/>covered?}
    C -->|Yes| D{Security<br/>clear?}
    D -->|Yes| E{Dashboard<br/>current?}
    E -->|Yes| G([GO])

    A -->|Yes| N([NO-GO])
    B -->|No| N
    C -->|No| N
    D -->|No| N
    E -->|No| N

    style G fill:#0f766e,stroke:#0f766e,color:#fff
    style N fill:#b91c1c,stroke:#b91c1c,color:#fff
    style S fill:#e2e8f0,stroke:#94a3b8,color:#0f172a
```

**A Go may still have documented exceptions, each with a named owner and a target completion date recorded in the sign-off comment. No exception is left open-ended.**

##** Health Metrics**

Reported by the QA Lead at the Friday meeting and mirrored on the QA Dashboard.

| Metric | Current |
|---|---|
| Open defects by severity | — |
| Defects escaped to production (last 30 days) | — |
| Median time from file to fix | — |
| Core journey automation coverage | — |
| Builds signed off without exception (last 5 releases) | — 

### Useful Links

| Resource | Link |
| :--- | :--- |
| Test app | [test-saayam.netlify.app](https://test-saayam.netlify.app) |
| Production app | [saayam.netlify.app](https://saayam.netlify.app) |
| QA repository | [saayam-for-all/qa](https://github.com/saayam-for-all/qa) |
| Data repo issues | [saayam-for-all/data/issues](https://github.com/saayam-for-all/data/issues) |
| New volunteer onboarding | [Onboarding wiki](https://github.com/saayam-for-all/docs/wiki/New-Volunteer-Onboarding) |
| Architecture | [Architecture wiki](https://github.com/saayam-for-all/docs/wiki/Architecture) |
| Access Hub form | [Google Form](https://forms.gle/Mg8J3fSvA7AAHVxq5) |
| Saayam YouTube | [@SaayamForAll1](https://youtube.com/@SaayamForAll1) |

**Browser & device matrix:** Chrome, Firefox, Safari — desktop and mobile

**Team meeting:** Fridays, 11:30 AM
**Team meeting:** Fridays, 11:30 AM

