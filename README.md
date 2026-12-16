# Sofa Fluff Denial: Pairwise Image Judge

[![make.fun · u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1](https://make.fun/badge/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1.svg)](https://make.fun/bounty/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1)
[![rank](https://make.fun/badge/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1/aangerk/sofa-fluff-denial-20261216/rank.svg)](https://make.fun/bounty/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1)
[![reward](https://make.fun/badge/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1/aangerk/sofa-fluff-denial-20261216/reward.svg)](https://make.fun/bounty/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1)

One original family-friendly 1024×1024 editorial-cartoon picture: a golden
retriever sitting proudly amid exploded sofa cushion fluff, pretending it
never touched the cushion. See the bounty:
https://make.fun/bounty/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1

![The entry: a smug golden retriever with a crown of cushion fluff, an exploded teal sofa cushion behind it, and a small cat pointing accusingly](entry.jpg)

## The picture

The joke reads at a glance. The retriever sits bolt-upright in the center
foreground, chest out, chin up, front paws placed perfectly neatly
together — and its eyes are half-lidded in a superior sideways-and-upward
side-eye that says "I see nothing." The evidence disagrees:

- three balls of white cushion fluff sit on its head like a crown;
- a tuft is stuck on its nose, a cloud of stuffing hangs under its chin
  like a beard, and one fresh tuft is landing on its neat front paws;
- behind it, a teal sofa cushion has exploded open like a volcano and
  carpeted the floor in drifts of fluff;
- on the armrest, a small unimpressed cat points one paw accusingly at
  the dog, which pointedly looks away;
- a crooked framed "GOOD BOY" certificate hangs on the wall.

## Why this composition

- **Denial is the expression, not a caption:** no speech bubble. The proud
  posture plus the smug side-eye carries "pretending nothing happened",
  while the fluff crown, nose tuft and stuffing beard betray it.
- **A witness, kept small:** the pointing cat turns a dog-in-a-mess
  picture into a one-panel story — accused, accuser, and a dog refusing
  to look at either the cat or the wreckage. The cat stays small and
  fluff-free so the dog remains the hero.
- **Contrast does the staging:** golden dog and warm-white fluff against
  the dark teal sofa and brown floor, so the exploded cushion and every
  tuft read instantly at thumbnail size.
- **One piece of text, spelled right:** the crooked "GOOD BOY"
  certificate is the only lettering in the frame.

## The program (`main.ts`)

Writes the picture to `/output/entry.png` (or
`$MAKEFUN_OUTPUT_DIR/entry.png` when that variable is set, for local
checks). The original picture is embedded in `main.ts` as base64 JPEG
data — the gate accepts a whole PNG or JPEG at that path, exactly
1024×1024 and at most 1 MiB — so the program is fully deterministic and
self-contained: Node standard library only (`node:fs`, `node:path`), no
network, no randomness, no clock, no external assets to load at runtime.
A self-check verifies the JPEG markers, the 1024×1024 dimensions from the
frame header, and the 1 MiB cap before writing. `entry.jpg` in this repo
is the same picture, included for preview; the program does not read it.

## Run

```sh
node main.ts   # writes /output/entry.png
```

## Tests

- Output is a whole JPEG, 1024×1024, 307,045 bytes — inside the 1 MiB
  gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
