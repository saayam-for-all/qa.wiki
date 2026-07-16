Welcome to the Saayam QA Team Wiki. As a team, our goal is to ensure the platform remains stable, reliable, and accessible for everyone. To help our development team fix defects quickly, we maintain a strict standard for documenting issues.

Use this guide as your go-to reference whenever you identify a bug during a testing cycle.

1. Where to Log Issues
All defects must be logged directly under our main repository.

Repository Link: [saayam-for-all/webapp](https://github.com/saayam-for-all/webapp)

Action: Navigate to the Issues tab on the repository navigation bar, and click the green New issue button.

2. Standard Bug Report Template
A high-quality bug report minimizes back-and-forth communication. Copy and paste the template below whenever you create a new issue on GitHub.

Markdown
## [Bug]: Short, Descriptive Title of the Issue

### Description
A brief, clear summary of what the bug is and what triggers it.

### Environment
- **OS:** (e.g., Windows 11, macOS, iOS 17)
- **Browser/App Version:** (e.g., Chrome v125, Safari Mobile)
- **Environment:** (e.g., Staging, Production, Local)

### Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

### Expected Behavior
A clear description of what you expected to happen.

### Actual Behavior
What actually happens instead (include error codes if applicable).

### Visuals / Evidence
- [ ] Screenshot or Screen Recording attached (Drag and drop images/videos here)

### Priority / Severity
- **Severity:** (Low / Medium / High / Blocker)
3. QA Team Best Practices
Before hitting "Submit new issue," ensure your report meets our team's quality checks:

Isolate the Defect: Clear your browser cache or try an Incognito/Private window to verify the bug isn't caused by a localized browser state.

One Bug Per Issue: If you find three unrelated bugs on the same page, create three separate issues. Mixing issues makes tracking progress impossible.

Be Specific in Steps: Avoid vague language like "Click around for a bit." Write exact steps so anyone on the team can replicate the failure on the first try.

Leverage Console Logs: If a feature fails to load, right-click the page, select Inspect, open the Console tab, and take a screenshot of any red error messages.

QA Lead Note: Quality is a team effort. By keeping our issue tracker clean, organized, and descriptive, we help our developers deploy fixes faster and keep the Saayam web app robust. Happy testing, team!