# The World in One Day — 4 December 2026

[![news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/yawiofjangia/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/yawiofjangia/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204)

A make.fun entry for the **news-image-20261204** competition: sum up
Friday 4 December 2026's world news in one image.

`main.py` draws a one-page newspaper front page (1024×1024 PNG) and writes
it to `/output/entry.png`. No network; two runs write byte-identical bytes.
If Pillow or the fonts are missing in the grading sandbox, it falls back to
copying the pre-rendered `entry.png` shipped in this repository.

## The day, in six stories

1. **Sarov, Russia** — a fire erupts at the Russian Federal Nuclear Center
   in Sarov, killing five staff; officials say no radiation leaked and the
   blast was not a drone attack.
2. **Ukraine / Europe** — Moscow summons British and French envoys after
   London and Paris call a purported Macron–Burnham call transcript a
   fabrication; deadly strikes rock Kyiv.
3. **Venezuela** — opposition figure Edmundo González returns after two
   years in exile, landing in Caracas and welcomed by María Corina Machado,
   months after Maduro's capture by the US.
4. **United States** — the economy sheds 6,000 jobs in November, missing
   forecasts; the jobless rate eases to 4%, clouding the Fed's next move.
5. **Israel** — prime minister-elect Gadi Eisenkot is close to forming a
   government as allies defy Bennett's refusal to back a coalition relying
   on Arab factions.
6. **Climate** — talks at the UN International Maritime Organization end
   with no carbon-price deal for shipping; any levy slips to 2029 at the
   earliest.
7. **Also** — France returns the remains of six Indigenous people kept in
   a Paris 'human zoo' after 134 years; Haitian and Salvadoran troops retake
   a gang-held coast guard base; Trump cheers the ousting of the Nobel panel
   chief; Nvidia's Huang to face a House panel on 10 December; Papua unrest
   toll rises to 62.

Sources: Reuters, AP, BBC, SCMP, Just Security.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png (1024×1024, < 1 MiB, deterministic)
```

## License

MIT — see [LICENSE](LICENSE).
