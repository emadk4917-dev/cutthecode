Three free Claude Code skills, run by us this week (29 Nov 2026, Claude Code 2.1.332)

Source repo: https://github.com/anthropics/skills (Apache 2.0 licence files, last commit 16 Nov 2026, checked 29 Nov 2026)

1. frontend-design: built a one-page sample site (made-up business) in 69 seconds, 214K tokens. Catch: none seen in this run; it said it had not opened a browser.
2. webapp-testing: FAILED on its first try (Playwright wanted browser build 1255, we had 1243). Claude pointed it at the installed browser: screenshot saved, 0 console errors, 25 seconds.
3. theme-factory: restyled the page with the Ocean Depths theme in 20 seconds. Catch: it swapped our web font for a system font (DejaVu Sans) and picked the theme itself instead of showing the picker.

Install (all three): git clone https://github.com/anthropics/skills, then cp -r skills/skills/<name> .claude/skills/ inside your project. Start a new Claude Code session, then ask for the skill by name.
