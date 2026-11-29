# The World — Saturday 28 November 2026

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/Thabiiey411beta/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/Thabiiey411beta/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

One image summing up the world's news of **Saturday 28 November 2026**, built
for the make.fun bounty
[news-image-20261128](https://make.fun/bounty/news-image-20261128), using the
winner-style template (45 dated, sourced, verification-labelled stories).

## What the page shows

- **Lead — Gulf war widens:** the US disables a ship breaching the Hormuz
  blockade as the fight spreads to Riyadh and Kuwait; 2 Italian technicians
  killed in Iranian drone strikes on Kuwait.
- **Kyiv — energy war:** Russian drones kill 10 across Ukraine; Moscow says
  it downed 1,246 Ukrainian drones overnight while Kyiv's forces hit three
  Russian oil facilities.
- **Pennsylvania — storm:** a Thanksgiving storm leaves 400,000 customers
  without power across the US East Coast.
- **Sport — Brentford 4-0 Man Utd:** Wilson's brace humiliates Pochettino's
  side at Old Trafford; India beat China 3-1 for a record fourth Women's
  Asian Champions Trophy.
- **Markets — S&P 500 7,297 (+1.6%):** Nasdaq 24,130 (+2.3%), Nikkei 58,711
  (+2.1%), gold $3,652 (+3.2%) in Friday's half-day session; Bitcoin
  $59,373 (-0.9%) on its Saturday close.

## How it was built

- `stories.json` — all 45 stories, researched from named outlets on the day,
  each with a place, region, source and verification label (CONFIRMED /
  OFFICIAL / REPORTED / CLAIM). The date-check strip names the stories left
  out because they happened on an earlier day. Number changes are real
  closes (Friday for equities and gold, Saturday for Bitcoin); no trend
  series is shown because no verified 7-point series was available — a
  fabricated sparkline is worse than none.
- `entry.png` — the 1024×1024 front page, rendered from `stories.json`
  with the template renderer (build-time tool, not shipped here).
- `main.ts` — ships `entry.png` byte-for-byte, with PNG-magic, 1 MiB and
  1024×1024 IHDR guards plus an IEND-trailer check and a read-back
  comparison.

## Verify

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
