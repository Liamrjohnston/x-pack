---
name: x-post
description: Write one post for X in the user's own voice, built to be forwarded, in real X form. Use when the user says "write a post", "write a tweet", "post about this", or hands over an idea, a result or a note to turn into a post.
---
# X Post: one post, built to be sent on

## 1. Load
Read `x-voice.md` if it exists (if not, offer `x-voice` and carry on plain). Read `../_shared/x-rules.md` and `../_shared/formats.md`.

## 2. Get the raw material
A post needs one true thing from the user's real work: a result, a mistake, a number, a lesson, an opinion they earned. If all they gave is a topic, ask one question: "What happened to you that makes you say this?" No real material, no post.

## 3. Write the body first, the first line last
1. State the one idea in a plain sentence. If you need "and", it is two posts.
2. Pick the format that fits the material.
3. Decide the job: something to **keep** (a list, steps, a map of stages) or something to **answer** (one flat opinion). Posts people keep get bookmarks, posts people answer get replies, and few get both. Examples: `../_shared/what-worked.md`, "Single posts".
4. Write the body in their voice: short lines, real names and amounts, no warm up.
5. Write the last line: the one someone would quote, or one clear ask.
6. Now write the first line. It can only promise what the body delivers. Run `x-hook` if you want options.

## 4. Fit it to X
- Count the weighted characters. Over 280 on a standard plan: drop whole points until it fits, keeping the strongest two or three. Never squeeze sentences into clipped fragments to save characters; a post that reads like a telegram does not sound like a person. The same goes for putting every sentence on its own line: join the ones that belong together. If everything matters, ask if they have a paid plan for a long post, or make it a thread.
- The first line must make sense to a stranger.
- A link may sit in the post. Lead with the value.
- No hashtags unless their voice sheet shows they use them. No tags to bait big accounts.

## 5. The forward test
Answer in one line: "Who sends this to whom, and what do they say when they send it?" If you cannot answer, the post is for you, not for them. Rework the idea, not the wording.

## 6. Clean and check
Run the `x-humanizer` count. Then `../_shared/honesty.md`: every number labelled, nothing invented.

## 7. Hand back
The post in a code block, ready to paste. Under it, three lines: the character count, the forward test answer, and a reminder to stay near the post for replies (the first 48 hours are its whole life). If they say they posted it, add the date, the first line and the kind of hook to `x-log.md`, so `x-week` can see what worked. One version, not five. Offer a second angle only if asked.
