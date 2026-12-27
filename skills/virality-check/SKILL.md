---
name: virality-check
description: Run a Blossom Virality Check on a TikTok or Instagram post. Use when the user shares a post link and asks why it did or did not perform, what holds it back, what to change, or asks for a breakdown or score of that post.
---

A Virality Check is a fresh analysis of one public TikTok or Instagram post, run through the Blossom connector.

## Steps

1. Get the post URL. It has to be a public TikTok or Instagram video.
2. Look before running. Call `list_analyses` and check whether this URL was already analyzed in the workspace. If it was, read that result with `get_analysis_status` and skip the new run. Each new check counts toward the account's analysis allowance, so the same post is not run twice.
3. Run it. Call `trigger_analysis` with the URL, and tell the user it takes about half a minute.
4. Wait for the result. Call `get_analysis_status` with the returned `analysis_id` about every five seconds until the status is `complete` or `failed`.
5. If it failed, say what the tool reported and ask whether the post is public and the link is right. Run it again only if the user asks.

## Writing the answer

- Lead with the finding: the weakest part of the video and the one change with the most leverage.
- Give times in seconds when the result has them, for example "the payoff comes at 0:28".
- Then the scores, briefly. Use the numbers as returned.
- Close with what already works, in one line.
- To show how others handle the weak part, use `list_videos` or `search_hook_picks` for examples from the same niche.
- A check reads the post as it is. It is a diagnosis, not a promise of views.
