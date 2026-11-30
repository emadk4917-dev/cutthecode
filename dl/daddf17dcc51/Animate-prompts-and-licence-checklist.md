TWO PROMPTS (paste into Claude Code in a folder with script.txt and a fonts folder)

1. Read script.txt. Build the animated explainer as a vertical MP4 (1080x1920, 30 fps, <SECONDS> seconds, no audio) called explainer.mp4. Python with Pillow and numpy or OpenCV, then ffmpeg. Style: background <HEX>, accent <HEX>, white text, <FONT> from the fonts folder only, no downloads. Write build.py and run it once. Tell me honestly what you checked and what you did not.

2. Look at frames from every scene (at least one per scene, one from the middle of each animation). Fix any overlap, clipping or misalignment, re-run build.py and look again.

ASSET LICENCE CHECKLIST (before you publish an animation Claude built)
1. Fonts: use only fonts with a licence you have read (we used Inter, SIL Open Font Licence 1.1, from our own fonts folder). Tell Claude: fonts folder only, no downloads.
2. Images and logos: draw shapes in code, or use files you own or that are licensed for reuse. A product logo only to refer to that product, never altered.
3. Music and sound effects: only tracks you are licensed to use. This prompt makes silent video.
4. Text Claude invented: placeholders (it told us it made up our three title cards) must be replaced with real text before you publish.
5. Numbers on screen: every figure needs a real source and date. A bar that is not to scale must say so.

Real run, 30 Nov 2026, Claude Code 2.1.332: one script.txt, 15 s vertical explainer, 3 renders, 84 s in total. First-render defects Claude found itself by looking at frames: caption words at uneven heights, and a big tag covering the caption.
