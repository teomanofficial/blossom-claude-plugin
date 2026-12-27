---
name: plan-a-video
description: Plan the opening and the ask of a short video with Blossom. Use when the user is about to film or script a TikTok, Reel or ad and asks how to open it, what to show in the first seconds, what first line to say, or how to ask for a follow, save or comment.
---

Build the plan from real videos in Blossom's library, through the Blossom connector. Start from what the user wants to say. The examples support their idea, they do not replace it.

## Steps

1. Get the video in one sentence: the product or subject, and anything fixed about the shoot (no face, no talking, a location, a length). Ask only for what is missing.
2. What the first seconds show. Call `search_hook_picks` with that sentence in `q`. It returns physical openings from breakout videos, with how to film each and real examples. The card shows them, so the reply says which one to pick for this video and how to film it.
3. The first line. Call `search_openings` and describe in `q` what the sentence should do, for example "warns the viewer about a mistake they are already making". To choose a device on purpose, call `list_opening_devices` first, then search with `by` set to `device`. Write the user's line from a skeleton, in their words and about their subject.
4. The ask, when the video ends on one. Call `get_cta_benchmarks` with the niche and `max_duration_sec` before recommending any call to action, since asking does not help in every niche and length. If it helps, call `search_ctas` for real wording.
5. Supporting tactics, when the user wants more. `get_tactic_combinations` shows which tactics go together.

## Writing the answer

- Give one plan: the opening shot, the first line, and the ask if there is one. Offer one alternative at most.
- Name the source video behind each choice and link it when the tool returned a link.
- A multiplier describes the source video. It is not a forecast for the user's video.
- `matching_videos` counts breakout videos that opened this way. It is not a success rate.
- Use only the numbers the tools returned.
