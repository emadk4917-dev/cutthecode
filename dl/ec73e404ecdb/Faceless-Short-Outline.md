HOW A CUT THE CODE SHORT IS MADE (the faceless pipeline, 6 steps)

1. REAL RUN. Do the thing first with Claude Code (claude -p --output-format json keeps tokens, time and result). No run, no Short.
2. SCRIPT. Ask Claude for the script in TAKES OF TEN WORDS OR FEWER: two-take hook, promise, three counted steps, one failure with a real result, a re-hook, one honest catch, one step to copy, one question, one CTA word.
3. VOICE. An AI voice reads each take whole (never edit inside a take); regenerate only the takes a check flags. Say it is AI in the caption.
4. RENDER. Code draws every frame from a fixed template (1080x1920, 30 fps); the real run's files are the on-screen proof.
5. GATES. Automatic checks try to reject it: loudness, voice cut and integrity, motion, safe zones, captions, pace, a fail banner early, the CTA.
6. CAPTION + BOOK. Title with three keywords, the link on line 1, the honest run description, the AI-voice line.

Honest catch: a human still sets the rules and checks the result. On one Short (29 Nov 2026) the voice-integrity gate flagged 5 words and 4 takes were regenerated; the whole build took about 40 minutes from first run to finished files.

Script prompt (paste into Claude):
Write my script as takes of ten words or fewer: a two-take hook, a promise, three counted steps, one failure with a real result, a re-hook, one honest catch, one step to copy, one question, one CTA word. Use only what happened in this run: <paste your run notes>.
