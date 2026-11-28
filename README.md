# The World in One Day — Friday 27 November 2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/ipaludhi/world-in-one-day-27-nov-2026/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/ipaludhi/world-in-one-day-27-nov-2026/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A one-page newspaper front page that sums up the world's news of
Friday 27 November 2026 in a single image: **36 verified stories across
7 regions** — the Kuwait drone strike that killed two Italians, the Gaza
strikes and Hamas weighing a response, Trump's "fake GDP" probe demand,
Kyiv hit by missiles, the Thanksgiving nor'easter that postponed Macy's
100th parade for the first time, Black Friday, and New Zealand's final
election count.

An entry for [make.fun's news-image-20261127 bounty](https://make.fun/bounty/news-image-20261127).

## How it works

`poster.html` is the front page (rendered once, deterministically, to
`entry.png` at 1024×1024). `main.ts` (Node 22, stdlib only, no network)
copies that image to `$MAKEFUN_OUTPUT_DIR/entry.png`, verifying the PNG
magic bytes first. It never deletes the output directory.

## Verify

```sh
node main.ts            # writes entry.png to /output (or $MAKEFUN_OUTPUT_DIR)
```

Two runs produce byte-identical output. See `../work/STORIES.md` in the
build notes for the source of every story (kept out of this repo).
