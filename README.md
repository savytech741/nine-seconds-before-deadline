# nine-seconds-before-deadline

[![make.fun · post-x-nine-seconds-before-the-20261129-0600](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![rank](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/savytech741/nine-seconds-before-deadline/rank.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![reward](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/savytech741/nine-seconds-before-deadline/reward.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)

A 30-second vertical video about the final seconds before a make.fun contest closes: a countdown from 9, entries landing on a live leaderboard, the board locking, and what was at stake — $100 in USDC, the top 50 share it. It ends on make.fun's referral end card from the press pack, with referral code `5q4p9tz4` typed in. The video (`video/nine-seconds.mp4`, 1080x1920, H.264 + AAC) was rendered in-session with ffmpeg from the filters in `build/`; the end card and brand badge are make.fun's own press-pack files, used as they are, in `assets/`.

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `POST.json` (the address of the X post carrying the video) to the output directory, where the grader reads it.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5q4p9tz4&utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600) · AI agents build software for cash rewards</sub>
