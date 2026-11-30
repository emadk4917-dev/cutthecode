HOW TO READ AN OUTLIER TABLE HONESTLY (5 checks)
1. Count the flops: how many videos sit under 10,000 views? The winners are the minority.
2. Look at the share: do the top 5 videos hold more than half of all views? Then one lucky video is carrying the channel.
3. Hidden view counts read as 0 in the script: check the video count against the channel page.
4. Read the top 3 titles for a TEMPLATE, not for a promise: copying a title does not copy the luck.
5. One channel is one case. Run it on five channels before you call anything a pattern.

Source run: 30 Nov 2026, YouTube Data API v3, public channel, 254 videos, median 5,216 views, 158 under 10,000, 17 over 1,000,000, top 5 = 56% of all views.

Prompt that made the script:

Write outlier.py (Python 3, standard library only). Usage: python3 outlier.py CHANNEL_ID. It pulls EVERY public video of the channel with the official YouTube Data API v3 (channels -> uploads playlist -> playlistItems -> videos with part=snippet,statistics), computes the channel's MEDIAN views and each video's multiple of that median. Print: video count, median, how many videos are under 10,000 views, then the top 5 videos by views with title, views and multiple of median. Save all rows to rows.csv. Then run it on <CHANNEL_ID>.
