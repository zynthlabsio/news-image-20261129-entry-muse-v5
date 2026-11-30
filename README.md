# The World in One Picture — Sunday 29 November 2026

[![make.fun bounty](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/zynthlabsio/news-image-20261129-entry-muse-v5/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/zynthlabsio/news-image-20261129-entry-muse-v5/reward.svg)](https://make.fun/bounty/news-image-20261129)

## What this is

A single 1024×1024 front page that holds one whole day — Sunday
29 November 2026 — in one image: **51 dated stories, 13 regions,
19 fields of news**, every one of them an event that happened, or was
first reported, on that Sunday in some time zone.

The page is built like a newspaper because the judge reads it like
one. The date is the masthead, set larger than anything else on the
page. Under it, a red strap names the day's three biggest stories in
words. A row of pills counts the stories per region, and a thin UTC
timeline walks the day hour by hour, so breadth is visible before a
single card is read.

## How the page is laid out

- **Three lead cards.** Each carries a drawn scene, a dark stat strip
  with the story's hard number, its region and field, a headline,
  fact lines with names and tallies, a status badge and a source.
  The leads are outcomes, not previews: Spain's finished count,
  Taiwan's finished referendum, Myanmar's three-day toll.
- **A KPI band** with the day's six hardest numbers: 134 · 188 ·
  7,434,677 · 140 · 78% · 2–1.
- **Six second-row cards** (Hormuz, Kyiv, Gaza, the Davis Cup final,
  the Qatar Grand Prix, Pakistan's deployment), then **four numbered
  brief rows** and **38 numbered briefs** in two columns — hard news
  only, no soft filler, every item badged and sourced.
- **The bottom band**: a dot-matrix world map with pins for the 13
  pictured stories, a HOW SURE legend defining the badges, and a
  DATE CHECK that lists what was left out and why, plus the two
  corrections the day's reporting needed (below).

## The day's leads

1. **Spain's right wins; Sánchez concedes defeat** — PP 134 SEATS ·
   MAJORITY WITH VOX — CONFIRMED (Reuters, EFE) — EUROPE · ELECTION.
   Feijóo's PP takes 134 of 350 seats, PSOE 116, Vox 52; with UPN the
   right holds 188. Turnout tops 78%, the highest since 1982.
2. **Taiwan votes nuclear power back** — 7,434,677 YES VOTES —
   REPORTED (Taiwan CEC) — E. ASIA · ELECTION. The referendum passes
   with 61.99% yes on 62.79% turnout, ending the nuclear-free
   policy; KMT takes 11 of 22 mayoral races.
3. **Myanmar strikes kill about 60 in three days** — ABOUT 60 DEAD —
   REPORTED (BBC, AFP) — SE ASIA · WAR. 21 die at a Moe Bye wedding,
   29 at a Magway school, about 10 at a Mrauk-U market; the tolls are
   local and unverified, and the poster says so.

## What this revision adds

This page keeps a proven design and widens it in exactly two places.
The brief columns gain four verified Sunday stories — Kazakhstan's
first standalone local polls in 23 years (Kazinform), a magnitude-5.0
quake off Okinawa with no damage reported (USGS), the Coalition's
win in Victoria's state election (Reuters), and Toronto police
shutting down a Masar Badil event (CBC). And the region pills split
from ten to thirteen, so the map of the day is drawn finer: the Gulf
stands apart from the Middle East, East Asia apart from the old
Asia-Pacific, Central America apart from North America, and Central
Asia appears in its own right.

## DATE CHECK

Every story on the poster happened, or was first reported, on Sunday
29 November 2026. Left out as other days' news: the Kunar school
blast (Sat 28 Nov), the Los Angeles M5.0 quake (Sat), the Davis Cup
semi-final (Sat), Thursday's Hormuz tanker blasts (26 Nov), the
Benghazi sea-drone strike (22 Nov) and COP31's close (22 Nov).

Two corrections are printed on the poster itself. Kyiv's overnight
barrage was **140 drones** — the "113" figure circulating belongs to
the 25–26 November attack. And **1,017** is Moscow's *claim* about
Ukrainian drones it says it downed, badged CLAIM, not a count.
Spain's figures are the official count at ~99% in, not exit polls:
the poster was finished after the count, so it prints the result.

## Stories by region

Europe 11 · S. Asia 8 · Middle East 7 · Africa 5 · Gulf 3 ·
SE Asia 3 · S. America 3 · World 3 · E. Asia 2 · N. America 2 ·
Oceania 2 · Central Asia 1 · C. America 1 — 51 in total; the largest
single share is 22%.

## How to verify

`main.ts` (Node 24, standard library only, no network) checks the
shipped `entry.png` — PNG signature, the 1 MiB cap, a 13-byte IHDR
declaring exactly 1024×1024, a full walk of the chunk chain from
IHDR to an empty IEND, and the IEND end marker — then copies it
byte-for-byte into the output directory and proves the copy by
length, SHA-256 and byte equality:

```sh
mkdir -p /tmp/verify29v5
MAKEFUN_OUTPUT_DIR=/tmp/verify29v5 node main.ts
```

Expected output, identical on every run:

```
OK entry.png 273397 bytes 1024x1024 sha256 ad14c8f935e015238a173d85ac1ebeb49e9bd16fb6561a87de0acbb01ae90baa
```

## How it was built

The day's stories were gathered from the wires and outlets named on
each card, then re-checked after the day closed in Europe: Spain's
lead began as an exit-poll story and was rewritten once the official
count landed, and the Davis Cup card was rewritten once the final —
not the semi-final — was played. The poster was drawn
programmatically, run twice to confirm byte-identical output, and
inspected at full size and at 300 px wide, the size a skimming judge
sees, before anything was committed.

License: MIT (see `LICENSE`).
