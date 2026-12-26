---
name: x-profile
description: Fix an X profile (name line, bio, pinned post, header, link) so a stranger knows in five seconds who this is and why to follow. Use when the user says "fix my bio", "review my profile", "pinned post", or is getting views but no follows.
---
# X Profile: turn a click into a follow

A profile click scores nothing in the public ranking code. A follow scores 4.0 (`../_shared/x-rules.md`). So the profile has one job: turn the person who clicked from a reply or a post into a follower.

## 1. Get the current profile
Name, handle, bio, location, link, header image, pinned post, and the last 5 posts. Pasted text or a screenshot. Ask who they want following them and what those people get.

## 2. The five second test
Read only the name line and bio, once. Answer:
- Who is this for?
- What do I get if I follow?
- Why believe them?
Any blank is the thing to fix.

## 3. Score it
Give each part 0 to 2: name line, first words of the bio, proof, link, pinned post, header, and whether the last five posts match. That is a score out of 14. Be strict, because most first scores should be low. Start with the part that lost the most.

## 4. Rewrite, in this order
- **Name line:** their name, plus two or three words on what they do if there is room. No emoji walls.
- **Bio:** what they do in the first few words, then who they help and with what, one real proof with a number (theirs), and what they post about. Under 160 characters. Plain words from `x-voice.md`. No "passionate", "guru", "helping you unlock".
- **Link:** one link, to the single next step. A list of ten links loses people.
- **Pinned post:** their best proof or their best free thing. It should work for someone who has never seen them. An introduction or their most useful post are the two that growing accounts choose (`../_shared/what-worked.md`, "Profiles"). If nothing fits, write one with `x-post`.
- **Header:** one line of text that repeats the promise, or a real photo of the work. Describe it. Do not generate fake results or fake logos.

## 5. Check the last five posts
Does the feed match the bio? A bio that says pricing advice above five posts about lunch breaks the promise. Name the mismatch.

## 6. Hand back
Before and after for each part, the score before and after, the bio's character count, and the one change to make first if they only make one. Two bio options at most.

## 7. Honest edges
Proof must be real and theirs: no invented client counts, revenue or follower numbers. If they are new, the proof is what they are doing in public and what people will learn from it. Rules: `../_shared/honesty.md`.
