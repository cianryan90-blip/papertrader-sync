# Analyst note, 2026-12-18 (Dublin)

**Cards today: 3 momentum (NOT, EGLD, FRAX), 0 catalyst.**

## What I checked
- status/latest.md (00:47 UTC): kill switch off, equity 50.00 USDT, no open or waiting bets, 0 graded.
- shortlist/latest.json: run_at 2026-12-17 15:45 UTC, about 13.9 hours old at 05:39 UTC, so **fresh** (under 24h). Nothing halted, no red flags or unlocks listed, and no new listings. Fear & Greed is 8 (Extreme Fear).
- Prices: CoinGecko API (api.coingecko.com simple/price), last updated 05:38–05:39 UTC. Each coin was cross-checked on its Binance price page (binance.com/en/price/notcoin, /multiversx-egld, /frax-share, /floki-inu), last updated 05:11–05:23 UTC. Each page links to a USDT spot market and shows no delisting notice.
- Delistings: Binance's December spot delisting is still GLMR, GNS, HEI and MOVR on Dec 22. PNUT is losing its futures contract only. None of today's cards is affected (search results: coinstats.app, beincrypto.com, coinalertnews.com).

## Feedback learned
- Yesterday's file (Dec 17): FRAX was refused because the price had moved +20.2%, and VTHO because it had moved +4.6% by the time the Mac checked, 10 hours after me. ARK passed but isn't in status, so I assume you didn't log it. The lesson is that the 2% rule is very tight for coins this volatile. I pulled prices again seconds before writing the file. **Check these cards early today if you can.** NOT (down 44% in 24h) and FRAX (up 21% in 24h) are the most likely to be refused for drift.
- The shortlist run_at was copied exactly (2026-12-17T15:45:42.180538+00:00). If the Mac runs a new scout before checking, the "shortlist isn't on this Mac" refusal from Dec 16 could happen again.

## Cards
- **NOT (Notcoin)** at $0.00029195. Rule card: volume 77.5x its 30-day average, +38% over 7 days.
  Killed by a drop to $0.00026276, or nothing happening within 5 days. Target $0.00035034. It had already fallen ~44% in 24h when I checked.
- **EGLD (MultiversX)** at $2.29. Rule card: volume 21.7x, +23.4% over 7 days.
  Killed by a drop to $2.06. Target $2.75. CoinGecko gives only 2 decimals for EGLD, so the levels are coarse.
- **FRAX** at $0.352303. Rule card: volume 8.5x, +113% over 7 days.
  Killed by a drop to $0.317073. Target $0.422764. This is FRAX's second day on the list after yesterday's drift refusal.

## Momentum candidates (rank order)
1. NOTUSDT: 77.5x, +38.0% → **card**
2. EGLDUSDT: 21.7x, +23.4% → **card**
3. FRAXUSDT: 8.5x, +113.0% → **card**
4. FLOKIUSDT: 5.8x, +5.5% → not reached (3 cards already made)

PNUT (6.7x, -66%) and MOVR (4.6x, -38.5%) didn't qualify because their 7-day change is negative. MOVR is also being delisted on Dec 22. FF is under 4x.

## Unlocks (dropstab vesting pages)
- NOT: none found. 100% unlocked since May 2024.
- EGLD: none found. Vesting finished in Jan 2023, and 0 is locked.
- FRAX: none found. Tracked rounds finished in Nov 2023, but 60% of supply is "untracked".

## Catalyst cards: none
- Binance listings: nothing new is announced for the rest of December. The last listings were Monad (Dec 2), bStocks (Dec 9) and the new stablecoin-quoted spot pairs for DOGE, SUI and XRP (Dec 16) (search results: coinranking.com, coingabbar.com, bitcoinworld.co.in).
- Market is in extreme fear, and I found no dated, under-priced mechanism that clears 3:1, so zero is the honest answer.

## Sources opened
api.coingecko.com simple/price; binance.com/en/price/notcoin, /multiversx-egld, /frax-share, /floki-inu (/floki is a dead page); dropstab.com vesting pages for notcoin, multivers-x, frax-share and floki-inu. Search results only: the delisting, listing and NOT news named above.
