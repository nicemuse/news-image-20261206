# Sunday 6 December 2026 in one picture

[![make.fun · news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/nicemuse/news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/nicemuse/news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

A Python program that draws Sunday 6 December 2026's world news as one
broadsheet image: **29 dated stories, 10 regions, 13 drawn scenes, a UTC
timeline, a map and a date check.**

Reko Diq siege ends · Five tankers ablaze · Barrow wins again.

## Run it

```sh
python3 main.py
# writes /output/entry.png (MAKEFUN_OUTPUT_DIR stands in for /output outside the grader;
# pass a path as argv[1] to choose the destination directly)
```

No network. The entrypoint is standard-library only, because the graded
Python image has no Pillow and no font files: following the kit's
simplest-entry pattern, `main.py` copies the finished `entry.png` the
repository holds, so two runs write byte-identical PNGs (207,754 bytes,
256-colour quantised). The image itself is drawn by `draw.py`: it runs a
built-in validator first (story counts, text fit, pin coverage, date-check
fit; it stops with exit code 2 if anything would be truncated) and its
output is byte for byte the `entry.png` in this repository.

This edition is a layout experiment: 29 stories instead of 45, with
larger card and body type, following the winning entries' lead (the
previous 45-story edition finished 1,001st of 22,739; the winner had 29
stories and clearly larger text).

## Files
- `main.py` — the entrypoint: copies `entry.png` to `/output/entry.png` and names any gate limit the picture is past
- `draw.py` — the drawing program: the day's news data for Sunday 6 December 2026 and the broadsheet drawing engine (Pillow), in one self-contained file; running it locally reproduces `entry.png` exactly
- `entry.png` — the finished image, drawn by `draw.py`

## How the day was chosen
The 13 cards and 16 also-listed stories follow the consensus of the
edition's leading entries at build time, checked against live news the
same morning. Stories from other days, and results still to come, are
named in the image's DATE CHECK rather than shown as Sunday's news.
Saturday-night events confirmed overnight into Sunday are marked Sat.
Seat and majority figures are written as explicit sums ("A x + B y = z ≥
threshold"), and intermediate counts are never stated as final results.
Precise figures appear once, at readable size; the DATE CHECK carries
dates only.

A make.fun news-image-20261206 entry.
