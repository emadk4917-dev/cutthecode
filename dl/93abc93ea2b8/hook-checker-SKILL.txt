---
name: hook-checker
description: Scores a YouTube Short's hook title against 5 checks drawn from my 33 Shorts (pulled 29 Nov 2026) and rewrites it once.
---
# Hook checker
Score the given title or first line against these checks. Median Short here: 238 views.

1. **Concrete object, not an abstract promise.** "Your local café's website looks like this. Claude fixed it" (1,072) and "Claude Code made a slow page 100x faster" (1,019) beat "The laziest way to make $1,000 a week" (52).
2. **Specific number or count early.** "Claude found £1,318 a year in subscriptions" (998) and "6 paid apps with free open-source twins" (923).
3. **Speaks to the viewer's own pain or setup.** "Why you keep hitting your Claude limit" (1,025) beats "What actually is Claude Code?" (24).
4. **Not about the channel or the making of videos.** "Our faceless channel after one week: 19 subscribers" (0) and "I was an idiot editing videos by hand" (176) both flopped.
5. **Free or cheaper swap for something paid.** "5 free apps that replace paid ones" (968) and "5 paid apps with free open-source twins" (869).

## Output format
- **Score:** X/5
- **Failed checks:** the numbers plus a few words each (or "none")
- **Rewrite:** ONE hook of at most 12 words that fixes the failures, in the style of the passing titles above.

Limits: 33 Shorts is a small sample, and the evidence is views only, with no retention or watch-time data.


---
Made by Cut The Code from our own 33 Shorts (YouTube Data API, 29 Nov 2026). Replace the example titles with yours: the checks only mean something for YOUR channel.

Prompt that made it:

shorts.csv is every YouTube Short on my channel (views, likes, seconds, title), pulled from the YouTube Data API on <date>. Read it.
Write ONE Claude Code skill file, SKILL.md, named hook-checker.
Rules: under 30 lines; YAML frontmatter with name and a one-line description; exactly 5 checks, each one only if the data supports it,
each citing 1-2 real titles with their view counts as evidence; then the output format: score out of 5, which checks failed,
and ONE rewritten hook. End with one honest-limits line (small sample, views only, no retention). Output only the file contents.
