# On Purpose, the reading room

words.woodle.quest: Gage Cass Woodle's own-name Substack pieces on a plain page.
No account, no app, no comments, no trackers, nothing loaded from Substack.

How it runs: every hour a GitHub Action reads the Substack feed, cleans each piece,
saves it to `posts/` (images to `images/`), and republishes the site.
Saved pieces stay even after they age out of the feed.

What actually happens right now: Substack's bot protection answers that hourly read
with a challenge page (HTTP 403) when it comes from GitHub's servers. The job does not
try to get around it. So each new piece is added by hand: a copy goes into `seed/`,
and the build uses the saved copies. Checked January 1, 2027 (UTC).

Own-name work only. Nothing from any other byline belongs here.
