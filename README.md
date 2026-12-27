# Blossom AI

See which hooks, formats and tactics beat a creator's usual views on TikTok and Instagram, with the videos behind each number.

Blossom breaks down short videos: what the first seconds do, the format, the tactics, and how far each video went past its creator's usual views. This plugin connects Claude to that library and adds three skills that know how to use it.

## Use it

Ask in plain words. Claude picks the skill.

- **Niche research.** "Which hooks are working in beauty right now?" Claude ranks hooks, formats and tactics by how far videos went past their creator's usual views, so a big account posting an average video does not top the list.
- **Plan a video.** "I'm filming a UGC video for a lipstick. How should I open it?" You get what the first seconds should show, a first line, and whether to ask for anything at the end. Each choice comes with the real video it was taken from.
- **Virality Check.** Paste a public TikTok or Instagram link and ask what to change. Claude runs the check and tells you what holds the video back.

Videos, hooks, formats and tactics come back as cards in the chat, each with its source video.

In Claude Code the skills are also commands: `/blossom-ai:niche-research`, `/blossom-ai:plan-a-video` and `/blossom-ai:virality-check`.

If your team makes its content in Blossom, Claude can also read your connected Instagram and TikTok accounts and their post numbers, draft or schedule a post, and work with the production board and the asset library. A draft reaches Instagram or TikTok only through a separate publish step.

## What you need

A Blossom account on a plan with connector access. Plans are at https://blossai.com/pricing.

After you install the plugin, connect Blossom when Claude asks and sign in with your Blossom account. Sign-in is OAuth, so there is no key to copy.

A Virality Check counts toward your plan's analyses. Claude looks for an earlier check of the same post before it runs a new one.

## Data

The plugin holds three skills, which are text files, and the address of the Blossom connector. It runs no code on your computer and stores nothing.

When Claude calls a Blossom tool, the connector sends the tool's name and its parameters (a search phrase, a niche, a post link) to api.blossai.com under your Blossom account. We log those requests against your account and keep the log for 180 days. We do not receive the rest of your conversation.

Privacy policy: https://blossai.com/privacy

## Help

Setup guide and the full tool list: https://blossai.com/docs/mcp

Support: support@blossai.com
