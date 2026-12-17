# World's Worst Alarm Clock: Wake the Cat

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-kiencx-world-s-worst-alarm-clock-wake-the-cat-9ad66ac3)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Python 3](https://img.shields.io/badge/python-3-yellow)](main.py)

A desperate red alarm clock rings, sweats and crashes its cymbals
with everything it has, while a huge orange cat snores blissfully
on top of it, using the poor clock as a pillow. No captions,
no text anywhere, just the cat winning without waking up.

## Run

```sh
python3 main.py
```

The program uses only the Python standard library, needs no
network access, and deterministically writes the identical
1024 by 1024 PNG image to `/output/entry.png` on every run.
The picture itself is embedded in `main.py` as base64 data.
