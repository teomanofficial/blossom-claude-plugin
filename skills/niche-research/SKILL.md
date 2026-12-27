---
name: niche-research
description: Research what works in a niche on TikTok and Instagram with Blossom. Use when the user asks which hooks, formats or tactics perform in a niche, wants example videos or creator benchmarks, asks what is trending, or asks whether something is rising or fading.
---

Answer from Blossom's library of analyzed videos through the Blossom connector, not from memory.

## Steps

1. Find the niche. Call `list_categories` and match the user's niche to a category. Pass its `category_id` on every later call, so the numbers come from that niche's own videos. If nothing fits, say so and ask which category is closest.
2. Pull what the question asks for.
   - Which hooks, formats or tactics work: `list_hooks`, `list_formats` or `list_tactics`.
   - One named hook, format or tactic: `get_hook`, `get_format` or `get_tactic`. If the user gave a name and no id, find it in the matching list first.
   - Example videos: `list_videos` with a plain description in `q` and `sort_by` set to `multiplier`.
   - What is breaking right now: `list_trending`, keeping the period the user asked for.
   - Rising or fading: `get_trend_timeline`.
   - Videos like one the user liked: `list_videos` with `similar_to`.
3. Rank by creator-relative reach (`median_multiplier`, `lift`, or the video's `outlier_multiplier`). Raw views favour big accounts whatever the video did.

## Writing the answer

- The connector draws cards for videos, hooks, formats and tactics. The user already sees the data there, so add the reading: what the top results have in common, what separates them from the rest, what the user could try.
- Give the sample size next to a number (`video_count`). Say so when a sample is too small to call.
- A pattern that appears in videos that did well is not proof that it caused the views. Present a recommendation as something to test.
- If a search comes back empty, say so and offer a wider window or a broader niche.
- Use only the numbers the tools returned.

Research reads only. Leave drafting, scheduling and publishing posts for when the user asks for them.
