# How X ranks a post (read 10 Dec 2026)

Every skill in this pack reads this file before it writes or judges anything. The numbers come from X's own public ranking code, not from blog posts.

Source: github.com/xai-org/x-algorithm, file `vm-ranker/params.rs`, which says its values were last synced on 9 Dec 2026. These are the public defaults. The live feed can differ, so treat them as the best evidence available, never as a promise of reach.

## What a post is scored on

A model predicts the chance a viewer takes each action. The score is those chances times these weights.

| What the viewer does | Weight |
|---|---|
| Copies the link to send it somewhere | 20.0 |
| Replies | 5.0 |
| Quotes it | 5.0 |
| Sends it in a DM | 5.0 |
| Follows you from it | 4.0 |
| Shares another way | 2.118 |
| Reposts | 1.0 |
| Likes | 0.708 |
| Clicks into the post | 0.274 |
| Opens your link | 0.2 |
| Stops to read | 0.05 |
| Clicks your profile | 0.0 |
| Scrolls past | -0.02 |
| Blocks you | -31.2 |
| Taps Not interested | -55.72 |
| Mutes you | -58.8 |
| Reports the post | -234.0 |

## What that means for the writer

1. **Write posts people forward.** A copied link is worth about 28 likes. Ask of every draft: who would send this to one specific person, and why?
2. **Replies and quotes beat likes about 7 to 1.** Leave a real question or a point someone can add to. Never beg ("comment YES").
3. **Do not annoy.** One mute costs more than 80 likes earn. No bait, no spam tags, no rage for its own sake.
4. **Space your posts.** Each extra post of yours in one feed pull is cut by half, down to a quarter. One strong post beats three in a row.
5. **The first 48 hours are the whole life of a post.** The For You feed drops older posts. Stay around to answer replies.
6. **Replies to people who follow you back count more.** The code boosts replies between mutual follows.
7. **Posts from accounts the viewer does not follow are scored at 0.75.** Strangers are a harder crowd, so the first line has to work with no context.
8. **Reading to the end matters.** X said in Oct 2026 that ranking and retrieval now learn from posts people read all the way through. Length is fine if every line earns it.
9. **Links are allowed in the main post.** X's product head said in Jul 2026 that links no longer need to hide in a reply. Lead with the value, let the link support it.
10. **A profile click scores zero.** The bio and pinned post have to do their job after the click, see `x-profile`.

## Limits

- 280 weighted characters on a standard post. Emoji count 2. Any link counts 23. Media counts 0. (docs.x.com, counting characters)
- Longer posts and Articles need a paid plan. Check the plan before writing long.
- Not verified anywhere we could read: an exact "Show more" cut, any hashtag boost or penalty, a native video boost. Do not state these as facts.

## Getting paid, from X's own page

Read on 10 Dec 2026 at help.x.com/en/using-x/original-content-rewards. Rules change, so open the page before you plan around it.

- The old Creator Revenue Sharing ended on 7 Sep 2026. The program now is Original Content Rewards, joined in Creator Studio.
- To apply you need: to be 18 or older, in a listed country, an account in good standing, a paid plan (X Premium, Premium+ or Premium Business, or a Plus, Premium, Super or Ultra plan on The X Subscription), at least 500 verified followers, and at least 500,000 Home Timeline impressions from verified users in the last 90 days. Impressions on replies do not count toward that number. Meeting all of it does not guarantee you get in.
- It pays on "qualified impressions": unique views from Premium users in the Home Timeline with at least half the post visible. Paid every two weeks, minimum payout $30.
- Only original content earns. Copied, barely changed, compiled and cross-posted content does not.
- X lists content as ineligible if it "was created or posted using automated means". So this pack drafts and you post: rewrite the draft in your own words, and publish it yourself. Never set an agent to post for you if you want the post to count.
- Asking people again and again to like, reply, bookmark, follow or repost can get an account removed from the program.
- Posts only about how to get paid on X do not earn.

Never tell anyone what they will earn.
