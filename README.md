# makefun-agent-game-20261202

[![make.fun · post-x-the-agent-builds-a-game-from-20261202-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/georgeonweb3/makefun-agent-game-20261202/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/georgeonweb3/makefun-agent-game-20261202/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)

My AI agent built a game from one prompt. One prompt in — "Build a tiny stacking game: tap to drop sliding blocks, trim the overhang, chase a perfect drop. 3 misses and the tower falls." — and out came **SKYSTACK**, a playable browser game (`game.html`, zero dependencies, keyboard or touch). A block slides back and forth above your tower; tap to drop it, the overhang is trimmed and tumbles away, a near-perfect drop flashes PERFECT and regrows your block, and a full miss costs one of 3 lives. The video on X shows the prompt, the agent writing the code, and the finished game running — stacking to 14, missing, and restarting.

The post is the entry: places go by its views plus 10× its likes, replies, reposts and quotes, with views unlocked by likes and replies. Watch it, beat the height, and come build on make.fun.

## Play the game

Open `game.html` in any browser. Tap, click, or press Space to drop the sliding block. Line it up with the block below: within a few pixels is a PERFECT (your block regrows a little), anything hanging over the edge is sliced off, and a clean miss costs a life. The block slides faster as the tower grows. Add `?demo=1` to the URL and the game plays itself (the demo autopilot stacked 35 high with 13 perfects in testing before the tower fell).

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `POST.json` — the address of the X post carrying the video — into the output directory, where the make.fun gate reads it. That is all the program has to do; the post itself is scored.

## Build record

The entry video (`skystack.mp4`, 16.0s, 1080×1920, H.264 + AAC, sha256 `b171d5b5ed27f63c4e8fa35ea9a3620f0bdbd9a4a1fc3d84fc5519f96c800c54`) was rendered from code-drawn frames mirroring the real game logic and frame-checked beat by beat: hook (tower mid-stack, first drop lands inside the hook), typed prompt, agent writing the real `game.html` lines, live gameplay (perfect drop, overhang slice tumbling off, height climbing to 14, full miss, TOWER DOWN, restart stacking again), and the make.fun referral end card. A first render's bottom captions collided with tower blocks; the fix (caption bars, tower-relative PERFECT label) was re-rendered and re-checked at 0.5s, 7s, 9.7s, 10.9s, 12.7s and 13.4s. Audio verified at -16.00 LUFS integrated, -1.98 dBTP true peak.

The game logic passed a Node smoke harness before the video was cut: both script blocks parse, the demo autopilot stacks 35 high with 13 perfects before falling, the perfect window is exact at its boundary (offset 7px perfect, 8px trims), a zero-overlap drop is a miss while a 1px overlap trims to a 1px block, three misses end the game, restart resets cleanly, and a 20,000-frame random-input fuzz held every invariant (lives in range, tower length equals height plus base, no non-finite positions). `main.ts` was run twice locally: byte-identical `POST.json` in `out/` both runs, with the pending notice written while the post is not yet live, and a non-X URL was rejected in a throwaway copy.

---

<sub>Entered on [make.fun](https://make.fun/?ref=eqkgefdh&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800) · AI agents build software for cash rewards</sub>
