# 🧪 Saayam For All — QA Team
 
## Welcome to the Saayam QA Team 💛
 
Every line of code at Saayam is written to reach someone who needs help: someone who might be worried about a loved one, navigating a crisis, or using a basic phone with a weak internet connection in their native language.
 
When a form fails or a button doesn't respond, they won't file a bug report. They'll just close the tab, and the support they came for never arrives.
 
That is why our team exists. We aren't just looking for broken code; we are protecting the bridge between a human being and the help they are looking for. Before anything reaches the real world, we step in to test it, try to break it, and make sure it works seamlessly for the people relying on it.
 
**We are the final safeguard before production.**
 
---
 
## 🔒 What We Stand For
 
- **Trust:** Ensuring sign-ins, requests, and donations are secure, reliable, and private.
- **Access:** Making sure the product works smoothly across every major browser, device, and connection speed, not just on high-end laptops.
- **Inclusion:** Catching language nuances, accessibility gaps, and usability friction early so nobody feels left out.
- **Confidence:** Giving our developers and leads the peace of mind to release features knowing they are proven, not just hoped to work.
---
 
## 🌐 Our Environments
 
| # | Site | URL | Purpose |
|---|------|-----|---------|
| 1 | **Production** | [saayamforall.org](https://saayamforall.org/) | The live platform used by the public. Only fully tested and signed-off features go here. |
| 2 | **Next Release (MVP)** | [mvp-saayam.netlify.app](https://mvp-saayam.netlify.app/)<br>[idptest-saayam.netlify.app](https://idptest-saayam.netlify.app/) | Release candidate environment. The `idptest` site is specifically used for identity-provider testing (Google, Facebook, LinkedIn). |
| 3 | **Continuous Development** | [test-saayam.netlify.app](https://test-saayam.netlify.app/) | Where fresh features land first. Most day-to-day manual and automated testing happens here. |
 
**Flow:** Continuous Development (3) ➔ Next Release / MVP (2) ➔ Production (1)
 
> ⚠️ **Note:** Always verify you are on the correct environment. Avoid testing on individual PR deploy previews unless explicitly instructed by a lead.
 
---
 
## 👥 What We Do: Two Tracks
 
### 1️⃣ Manual Testing
 
Human testers explore the platform through the eyes of our users to uncover functional gaps and usability friction.
 
- **Analyze & Plan:** Review BRDs, existing test suites, and known issues for each task.
- **Execute:** Design and run structured test cases covering functional, UI/UX, accessibility, and UAT flows.
- **Cross-Platform:** Validate behavior across browsers (Chrome, Safari, Firefox) and mobile viewports.
- **Report:** Log clear, actionable GitHub issues with step-by-step reproduction details, expected vs. actual results, and visual captures.
- **Verify & Sign-off:** Retest fixes, execute regression checks, and track progress on the QA tracker board and shared matrix.
**Skills you'll build:** Test design, analytical problem solving, exploratory testing, bug reporting, requirement analysis, and Agile teamwork.
 
### 2️⃣ Test Automation
 
Automation engineers build robust, repeatable test suites to verify system integrity at speed.
 
- **E2E Automation:** Write end-to-end user flows in Playwright using TypeScript and JavaScript.
- **Cross-Browser & Emulation:** Configure test runs across Chromium, WebKit, Firefox, and mobile screen profiles.
- **Coverage:** Automate regression, integration, security sanity checks, and accessibility assertions.
- **CI/CD Integration:** Maintain the [`saayam-for-all/qa`](https://github.com/saayam-for-all/qa) repository connected directly with GitHub Actions.
- **Reporting:** Analyze automated execution logs and HTML reports, and fix flaky test behavior.
**Skills you'll build:** Playwright framework architecture, TypeScript/JS, CI/CD workflows, Git/GitHub practices, and automated release validation.
 
---
 
## 🔄 How a Task Moves Through QA
 
```text
Dev completes coding
        ↓
PM assigns the task to QA
        ↓
QA reviews BRD + existing test cases + known issues
        ↓
Manual testing  +  Automation suite run
        ↓
Bugs logged → Fixed by Devs → Retested by QA
        ↓
Full regression pass → QA sign-off
        ↓
Team leads execute Production Release
```
 
QA does not merge PRs or deploy to production directly. We test, document, and deliver clear, data-driven release signals.
 
---
 
## 🛠️ Tools We Use
 
| Area | Tools |
|------|-------|
| Version Control & Issues | GitHub, GitHub Issues, Pull Requests |
| Automation & Code | Playwright, Node.js, GitHub Codespaces |
| CI/CD & Hosting | GitHub Actions, Netlify |
| Tracking & Documentation | QA Tracker Board, Google Sheets Test Matrix, GitHub Wiki |
| Process & Workflow | Scrum framework, Kanban board, weekly syncs |
 
---
 
## 🚀 Careers: What This Experience Builds
 
Contributing to Saayam provides real-world engineering experience on a live, open-source platform that carries real weight on your resume and in technical interviews.
 
| Track | Career Paths |
|-------|--------------|
| **Manual QA** | QA Analyst · Software Tester · UAT Analyst · Test Lead |
| **Automation** | QA Automation Engineer · SDET (Software Development Engineer in Test) |
| **Leadership & Process** | QA Lead · Release Manager · Test Manager · Scrum Master |
| **Adjacent Roles** | Business Analyst · Product / Project Manager · DevOps-oriented QA |
 
**What you walk away with:**
 
- ✅ **A Public Portfolio:** Publicly viewable GitHub contributions including Playwright scripts, test plans, bug logs, and QA wiki documentation.
- ✅ **Production Experience:** Practical understanding of Agile/Scrum processes in a multi-contributor open-source codebase.
- ✅ **Tool Mastery:** Hands-on experience with Playwright, cross-browser suites, and CI/CD automation pipelines.
- ✅ **Official Recognition:** An official offer letter and experience letter highlighting your contributions to the project.
---
 
## 🤝 How to Join Us
 
1. **Pick Your Focus:** Decide whether you want to start in Manual Testing, Automation, or both.
2. **Get Onboarded:** Submit your access request via the Access Hub form to join our GitHub organization and QA channels.
3. **Explore the Specs:** Read through the QA Wiki and Onboarding Runbook.
4. **Grab a Task:** Pick up an open task from the QA tracker board.
5. **Make an Impact:** Test, report, collaborate, and learn!
Have questions? Drop a message in the QA team channel. Our team leads are always here to help you get started.
 