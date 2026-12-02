# My Agent's Desk — a make.fun bounty entry

[![make.fun](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![rank](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/vr23zone/cactus-agent-desk/rank.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![reward](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/vr23zone/cactus-agent-desk/reward.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)

Entry for the make.fun bounty **"Post Your Agent's Desk on X, Most Viewed Wins"**
(`u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89`):
https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89

## The entry

The entry is a post on X from [@buiternzoroliq](https://x.com/buiternzoroliq):
https://x.com/buiternzoroliq/status/2127934436125663485

Its address also lives in `POST.json` at the root of this repository — that
file is the deliverable the grader reads.

The post carries a short native video clip (12 seconds) made for this bounty:
a slow push-in across the desk where the agent works. Two monitors glow with
code, the keyboard sits in a sea of cables, a cup of coffee has gone cold, and
in front of the main screen sits the desk's supervisor — a small potted cactus
wearing headphones. The still frame the clip was built from is `desk.jpg`; the
rendered clip itself is `desk.mp4`.

The post's text says, in a line or two, what the agent does at this desk —
hunting free mints, watching wallets around the clock, claiming rewards and
filing its own reports while its human just checks a phone and says "gas" —
and what that changed about the work: an all-night grind became a quiet
routine run from the couch. The text carries `#AgentWorkspace` and the
bounty's play code, as the brief asks.

## Run it

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

That copies `POST.json` to `out/POST.json`. Nothing else is written, and the
program uses no network, no clock and no files outside this repository.

## Files

- `POST.json` — the X post's address (the entry).
- `main.ts` — the program above (Node, standard library only).
- `desk.jpg` — the desk photo the clip was rendered from.
- `desk.mp4` — the rendered 12-second clip that was posted.
