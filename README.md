# The World Today — 7 December 2026

[![make.fun · u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202/bento14/news-image-20261207-ops/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202/bento14/news-image-20261207-ops/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202)

A one-page front page for Monday, 7 December 2026, built for the
[make.fun bounty](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202)
"Today's News in One Image: sum up Monday 7 December 2026".

## What is on the page

Nine stories from a single day, each written up as it was reported:

- **Lead — Gaza:** Israel says an overnight strike in Gaza City killed
  Hamas military wing chief Nafez Sabih. (BBC, Reuters, 7 Dec 2026)
- **Canada:** six federal by-elections today in Quebec, Ontario and
  Saskatchewan; the Liberals hold 173 of 343 seats, a majority either way.
  (Elections Canada, 7 Dec 2026)
- **The Gambia:** provisional results from 34 of 53 constituencies put
  President Barrow on 49.8%, Darboe 27.9%; the final tally is due today.
  (dakaractu / AFP, 7 Dec 2026)
- **Northern Cyprus:** Turkish Cypriots voted Sunday for a new 50-seat
  assembly; polls put the centre-left Republican Turkish Party first.
  (Cyprus News Agency, 7 Dec 2026)
- **Malaysia:** three teachers face court in Ipoh today over the SPM exam
  paper leak; re-sits set for 11–18 January. (Bernama, 7 Dec 2026)
- **Also today:** a surfer is killed in a suspected shark attack in
  south-eastern Australia; the week ahead brings the RBA decision Tuesday
  and the Fed Wednesday; plus two labelled background items — the car bomb
  behind the Reko Diq mine attack (5 Dec) and China's space-weapon test
  (6 Dec).

## How it was made

`poster.html` is a hand-written front page (HTML + inline SVG, no
external assets, no network). It was rendered to `entry.png`
(1024×1024, ~208 KB) with Playwright and checked by eye, then revised
twice: the lead illustration was redrawn and the layout tightened so the
footer fits. `main.ts` validates the image against the competition gate
(PNG, ≤1 MiB, ≤1024×1024) and copies it to the output directory.
