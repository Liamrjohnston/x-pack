# X Pack: 11 skills for writing and growing on X

Eleven skills. Each one does one job, in your own voice, built on how X ranks posts today (X's own public ranking code, read 10 Dec 2026) and on posts that did well in the last 90 days (read 26 Dec 2026).

Works in any agent that reads skills: Grok Build, Claude Code, Codex, Cursor.

| Skill | What it does |
|---|---|
| **x-voice** | Reads your past posts and saves a one page voice sheet, so everything sounds like you |
| **x-trends** | Finds what your customers are talking about on X today and gives you post angles with links |
| **x-post** | Writes one post in real X form, built to be forwarded |
| **x-hook** | Writes five first lines, scores them, and only keeps ones the post delivers |
| **x-thread** | Builds a thread people finish, and tells you when it should be one post |
| **x-humanizer** | Counts the AI tells ("delve", "leverage", "it's not X, it's Y"), strips them and puts your specifics back |
| **x-reply** | A 20 minute daily reply routine and replies that add something |
| **x-breakdown** | Takes a viral post apart, separates skill from luck, and writes your version |
| **x-repurpose** | Turns a video, newsletter or long post into a week of X posts |
| **x-week** | Plans your week from what you actually did, with posts spaced out and reply time booked |
| **x-profile** | Fixes your bio, pinned post and link so a click becomes a follow |

## Install

Paste this into Grok Build, or any agent that can read GitHub:

```
Install the skills from github.com/Liamrjohnston/x-pack. Copy every folder inside its skills folder, including _shared, into ~/.grok/skills. Show me what you copied and do not run anything else.
```

Or copy everything inside the `skills` folder yourself:

- Grok Build: `~/.grok/skills/`
- Claude Code: `~/.claude/skills/`
- Codex and others: `~/.agents/skills/`

Keep the `_shared` folder next to the skills. They all read it.

## Use it

Say what you want in plain words:

> Learn my voice from these posts.
> What should I post about today?
> Write a post about this.
> This sounds like AI, fix it.
> Plan my week.

Start with **x-voice**. Everything after it gets better.

## Three more setups

The `setups` folder has the prompts for the other three setups from the carousel:

- [Video Editing in Grok Bot](setups/video-editor.md)
- [An always-on agent in Grok Build](setups/always-on-agent.md)
- [A Bot that lines up your marketing week](setups/marketing-week.md)

## What it is based on

`skills/_shared/x-rules.md` has X's public ranking numbers. `skills/_shared/what-worked.md` has the real posts behind the advice, with links and counts, and says where the evidence is thin.

## What it will not do

It will not invent numbers, results or testimonials, promise reach or money, or post anything for you. Every skill hands back drafts and says what it could not check.

## Licence

MIT. See CREDITS.md for the sources it learned from.
