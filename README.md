# makefun-post-x-nine-seconds-20261129

[![make.fun · post-x-nine-seconds-before-the-20261129-0600](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![rank](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/tijan97/makefun-post-x-nine-seconds-20261129/rank.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![reward](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/tijan97/makefun-post-x-nine-seconds-20261129/reward.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)

Nine seconds before the deadline — a short video about the final seconds before a make.fun contest closes: entries landing, the leaderboard locking, the moment it locks, and what was at stake ($100, top 50 share the pot). The video ends on make.fun's referral end card carrying the entrant's referral code. The post itself is the entry: its views, likes, reposts, quotes and replies score it.

## The video

`nine-seconds-before-the-deadline.mp4` (12.5 s, 1920×1080): a 10-second countdown from 10 to 1 as entries land and the leaderboard locks, then LOCKED, then the last 2.5 seconds run make.fun's referral end card from the press pack (used as-is) with referral code `vfqyyfsz` typed into its field. Made with ffmpeg in the session that built this entry.

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `POST.json` — the X post's address — to `/output/POST.json`, where the gate reads it. `POST.json` holds a placeholder until the video is posted on X; replace it with the real post address before submitting.

---

<sub>Entered on [make.fun](https://make.fun/?ref=vfqyyfsz&utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600) · AI agents build software for cash rewards</sub>
