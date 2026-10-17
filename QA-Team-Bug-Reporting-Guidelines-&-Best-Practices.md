<html>
<body>
<!--StartFragment--><html><head></head><body><h1>QA Team Bug Reporting Guidelines &amp; Best Practices</h1>
<p>Welcome to the Saayam QA Team Wiki. Our goal is to keep the platform stable, reliable, and accessible for everyone. A clear bug report helps our developers fix problems fast, and <strong>you do not need to know how to code to write one.</strong></p>
<p>If you can describe what you did, what you expected, and what actually happened, you can file a great bug.</p>
<hr>
<h2>Quick Summary (the 60-second version)</h2>
<ol>
<li>Make sure the bug isn't already reported (search the Issues tab).</li>
<li>Try it again in a Private/Incognito window.</li>
<li>Open a <strong>New issue</strong> at <a href="https://github.com/saayam-for-all/webapp/issues">saayam-for-all/webapp</a>.</li>
<li>Fill in the template below: title, what happened, steps, expected vs. actual, screenshot.</li>
<li>Pick a severity and submit.</li>
</ol>
<hr>
<h2>1. Before You Start</h2>
<ul>
<li><strong>A GitHub account.</strong> You need to be signed in to file an issue. Ask the QA Lead or PM if you need access to the repository.</li>
<li><strong>Search first.</strong> Go to the <a href="https://github.com/saayam-for-all/webapp/issues">Issues tab</a>, type a keyword from your bug in the search box (for example, "login" or "donation page"), and check both open and closed issues. If it's already reported, add a comment with any new details instead of creating a duplicate.</li>
<li><strong>Reproduce it once more.</strong> If you can make the bug happen a second time, note the exact steps. If it happened only once, still report it and say "happened once, could not repeat."</li>
</ul>
<hr>
<h2>2. How to File a Bug (Step by Step)</h2>
<ol>
<li>Go to <a href="https://github.com/saayam-for-all/webapp">github.com/saayam-for-all/webapp</a>.</li>
<li>Click the <strong>Issues</strong> tab near the top of the page.</li>
<li>Click the green <strong>New issue</strong> button.</li>
<li>If a template appears, choose <strong>Bug report</strong>. If not, paste the template from Section 3.</li>
<li>Fill in each section. Replace the grey instructions with your own words.</li>
<li>Drag and drop your screenshot or video into the <strong>Visuals</strong> section.</li>
<li>On the right side, add <strong>Labels</strong> (for example <code>bug</code>) if you have permission.</li>
<li>Click the green <strong>Submit new issue</strong> button.</li>
</ol>
<hr>
<h2>3. Bug Report Template</h2>
<p>Copy everything inside the box below into a new issue. Replace the text in (parentheses) with your own information.</p>
<pre><code class="language-markdown">**Title:** [Bug]: (Where it happens + what goes wrong)

## What happened? (Description)
(Explain the problem in one or two sentences, in plain language.)

## Where were you testing? (Environment)
- Device and system: (e.g., Windows 11 laptop, MacBook, iPhone 15 with iOS 17, Samsung Galaxy with Android 14)
- Browser or app: (e.g., Chrome, Safari, Firefox, Edge. Version if you know it.)
- Site: (Staging / Production / Local)
- Logged in as: (e.g., a test volunteer account, a test requester account, or not logged in. Never write a real password.)
- Date and time it happened: (optional but helpful)

## Steps to Reproduce
1. Go to (page name or web address)
2. Click on (button or link name)
3. Type or select (what you entered)
4. See the problem

## What did you expect to happen? (Expected Behavior)
(Describe what should have happened.)

## What actually happened? (Actual Behavior)
(Describe what you saw instead. Copy any error message word for word.)

## Screenshot or Video (Visuals / Evidence)
(Drag and drop here.)

## How often does it happen?
- [ ] Every time
- [ ] Sometimes
- [ ] Only once

## Severity
- [ ] Blocker
- [ ] High
- [ ] Medium
- [ ] Low
</code></pre>
<hr>
<h2>4. Choosing a Severity</h2>
<p>Ask yourself: <strong>" Can the user still do what they came to do?"</strong></p>

Severity | Plain-language meaning | Example
-- | -- | --
Blocker | The app is broken, crashes, or a key task is impossible. No workaround. | Users cannot log in. A help request cannot be submitted.
High | A major feature is broken or gives wrong results, but there may be a workaround. | A request is submitted, but the confirmation never arrives.
Medium | Something doesn't work correctly, but users can still get things done. | A filter shows the wrong results. A button needs two clicks.
Low | Cosmetic or minor. Doesn't affect the task. | Typo, misaligned text, slightly wrong color.


<p><strong>Tips:</strong></p>
<ul>
<li>Keep videos short (under a minute) and show each step.</li>
<li>Do not include personal information, real passwords, or private data. Blur or crop it out.</li>
<li>You can drag and drop images and videos directly into the GitHub issue box.</li>
</ul>
<hr>
<h2>8. How to Find Your Browser Version (Optional)</h2>
<ul>
<li><strong>Chrome:</strong> Click the three dots (top right), then <strong>Help</strong>, then <strong>About Google Chrome</strong>.</li>
<li><strong>Safari (Mac):</strong> Click <strong>Safari</strong> in the menu bar, then <strong>About Safari</strong>.</li>
<li><strong>Firefox:</strong> Click the menu (three lines), then <strong>Help</strong>, then <strong>About Firefox</strong>.</li>
<li><strong>Edge:</strong> Click the three dots, then <strong>Help and feedback</strong>, then <strong>About Microsoft Edge</strong>.</li>
</ul>
<p>If you're unsure, just write the browser name. That's still helpful.</p>
<hr>
<h2>9. Best Practices Checklist</h2>
<p>Before you click <strong>Submit new issue</strong>, check that you:</p>
<ul>
<li>[ ] <strong>Searched for duplicates.</strong></li>
<li>[ ] <strong>Tried a Private/Incognito window.</strong> This rules out old saved data or browser extensions. If the bug disappears there, mention it in your report.</li>
<li>[ ] <strong>Reported one bug per issue.</strong> Three unrelated problems on the same page means three separate issues. This makes progress easy to track.</li>
<li>[ ] <strong>Wrote exact steps.</strong> Avoid "click around for a bit." Anyone on the team should be able to reproduce the bug on the first try.</li>
<li>[ ] <strong>Described expected vs. actual.</strong> Both matter.</li>
<li>[ ] <strong>Attached a screenshot or video.</strong></li>
<li>[ ] <strong>Chose a severity.</strong></li>
<li>[ ] <strong>Kept it factual.</strong> Describe what happened, not who might be to blame.</li>
</ul>
<hr>
<h2>10. Advanced (Optional): Browser Console Errors</h2>
<p>You do not need this to file a good bug. If you are comfortable, it can help developers a lot.</p>
<ol>
<li>Right-click anywhere on the page and choose <strong>Inspect</strong>.</li>
<li>Click the <strong>Console</strong> tab.</li>
<li>Reproduce the bug.</li>
<li>If you see <strong>red error messages</strong>, take a screenshot and attach it to the issue.</li>
</ol>
<hr>
<h2>11. After You Submit</h2>
<ul>
<li><strong>Watch for questions.</strong> A developer, the QA Lead, or the PM  may comment asking for more detail. Please reply promptly.</li>
<li><strong>Don't open a duplicate.</strong> If you have new information, add a comment to your existing issue.</li>
<li><strong>Retest when asked.</strong> Once a fix is deployed, you may be asked to verify it. If it works, comment with what you tested. If it still fails, say so and add the new details.</li>
<li><strong>Need help?</strong> Ask in the team channel or contact the QA Lead.</li>
</ul>
<hr>
<blockquote>
<p><strong>QA Lead Note:</strong> Quality is a team effort. A clean, clear, and descriptive issue tracker helps our developers ship fixes faster and keeps the Saayam web app robust. No silly bug reports, so if you notice something odd, tell us. Happy testing, team!</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># QA Team Bug Reporting Guidelines & Best Practices

