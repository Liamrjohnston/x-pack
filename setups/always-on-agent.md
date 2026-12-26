# Setup 3: An always-on agent in Grok Build

Five jobs on a timer. Each one writes a file for you to read. None of them post, reply or message anyone.

## Start it

1. Make a folder and open Grok Build in it:

```
mkdir -p ~/always-on/{leads,briefs,snapshots,drafts,reports} && cd ~/always-on && grok
```

2. Paste the jobs below one at a time. Change the words in [brackets] to your business first.
3. Leave that session open and your computer awake. Grok Build's own docs say a `/loop` job stops by itself after 7 days, so start it again each week.

Each job starts once straight away, then repeats. Every run uses your plan's usage, so begin with one job and add the rest when you like what it writes.

## Lead finder, every 2 hours

```
/loop 2h You are my lead finder. I help [who you help] with [what you do]. Search X for public posts from the last 48 hours where someone is asking for help with that. Write leads/ plus today's date (YYYY-MM-DD).md with up to 8 leads, best first. For each: the handle, the link to the post you opened, one line on what they asked, and a reply draft under 240 characters that gives one useful step. No pitch, no link, no hashtags. Use the x-reply skill for the drafts. If the file exists, add only new leads. Drafts only: never post, reply, like, follow or message anyone. Only posts you actually opened.
```

## Price watch, every 6 hours

```
/loop 6h You are my price watch. Open these pages: [competitor pricing page 1], [page 2], [page 3]. Save the plan names and prices shown today to snapshots/ plus today's date (YYYY-MM-DD).md. Compare with the newest earlier file and put any change at the top under "What changed". If there is no earlier file, write "First run". If a page will not open or hides its prices, say so and do not guess.
```

## Morning brief, every day

Start this one at the time you want it each morning.

```
/loop 1d You are my morning brief. I help [who you help] with [what you do]. Search X and the web for what they talked about in the last 24 hours. Write briefs/ plus today's date (YYYY-MM-DD).md, under 300 words: first the single thing worth my time today, then the 5 topics with the most talk. For each topic give one line on what people are saying, 2 links you opened, and one post idea. No numbers you did not read.
```

## Post drafts, every day

Start this one after the brief.

```
/loop 1d You are my post writer. Read the newest file in briefs/. For its top 3 topics, write one X post each with the x-post skill, then run the x-humanizer skill on it. Save them to drafts/ plus today's date (YYYY-MM-DD).md with the character count and source link under each. Drafts only. Use only facts that are in the brief.
```

## End of day report, every day

Start this one in the evening.

```
/loop 1d You are my end of day report. Read today's files in briefs/, leads/, drafts/ and snapshots/. Write reports/ plus today's date (YYYY-MM-DD).md, under 200 words: what got done, what is waiting on me and which file it is in, one thing that could make or save money and why, and anything that failed. Only use what is in the files.
```

What happened when I ran it: the lead finder found 7 leads on its first run and 4 new ones on its second.
