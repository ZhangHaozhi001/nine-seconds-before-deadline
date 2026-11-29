# Nine Seconds Before the Deadline

[![make.fun](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)
[![rank](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/ZhangHaozhi001/nine-seconds-before-deadline/rank.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)
[![reward](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/ZhangHaozhi001/nine-seconds-before-deadline/reward.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)

A 10-second video about the last seconds before a contest closes, made for the
[make.fun bounty "Nine seconds before the deadline"](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600).
Entries flood in, the board settles, one last entry slips through at the line,
and the board locks — then make.fun's referral end card closes the video.

## The video

`final-16x9.mp4` — 1920×1080, 30 fps, H.264 + AAC, 10.0 seconds, made entirely
with ffmpeg on this machine (no external footage, no generator, no stock):

- **0.0–7.5 s — the countdown.** A giant 10 → 0 ticks down one number every
  0.75 s on a dark background. Entry cards ("NEW ENTRY") slide in from the
  right and stack up in make.fun magenta, purple and cyan while the board bars
  grow in at the bottom left. At 0 the board reads `LAST ENTRY IN` / `LOCKED.`
- **7.5–10.0 s — the referral end card.** make.fun's transparent 16:9 card
  from the press pack, used as it is, laid over the last 2.5 seconds while the
  clip underneath blurs (Gaussian sigma 28) and desaturates (0.35) with a
  0.8-second ease-in, exactly as the press pack's guide prescribes. My referral
  code `gyf4n4nd` is typed into the card's field once it rests (t ≈ 8.93 s),
  after covering the blinking caret with white.
- **Sound.** A short tick each countdown step (880 Hz) and a low lock tone
  (150 Hz) at the lock — both synthesized with ffmpeg, no audio files.

Why this shape: the brief is the final ten seconds, so the video is one
uncut countdown — the number is the hook in the first frame, the cards are the
entries arriving, and the lock is the payoff. Nothing on screen is bought or
borrowed: every frame is drawn by ffmpeg `drawtext` / `drawbox` expressions
in this session.

## The post

The video is posted natively on X from the public account @0xMogul, with the
post's text carrying the bounty line and the play code
`makefun-bison-pixel-nectar`. `POST.json` at this repository's root holds the
post's address:

```json
{"url": "https://x.com/<handle>/status/<id>"}
```

Places go by the post's score — views + 10 × (likes + reposts + quotes +
replies) as make.fun reads them after the deadline. The top 50 share $100.

## The program

`main.ts` (Node 22, standard library only) reads `POST.json` from the
repository, checks it is a JSON object with a string `url`, and writes it
unchanged to `/output/POST.json`. That is all it does: the house reads the
post itself.

Run it the way the grader does:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`out/POST.json` is then byte for byte this directory's `POST.json`.
