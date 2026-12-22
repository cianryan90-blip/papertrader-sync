# Analyst note, 2026-12-22 (Dublin)

**Cards today: 3 momentum (LUNA, RESOLV, PHA), 0 catalyst.** File: inbox/claude_2026-12-22.json

## What I checked
- **status/latest.md** (2026-12-21 20:35 UTC): kill switch off, equity 50.00 USDT, no open, waiting or finished bets.
- **shortlist/latest.json**: run_at 2026-12-21 09:40 UTC, about 20 hours old. **Not stale**, so momentum cards are allowed. Fear & Greed is 14 (Extreme Fear). No new listings, unlocks, halts or red flags in it.
- **Binance announcements**: the first page of the delisting list names none of the three coins. The first page of the new listings list shows no new crypto spot listing since PREDICT (Dec 10-11).
- **Web searches** for unlocks, token launches, votes and upgrades.

## Cards
All three follow the fixed rule: stop 10% below, target 20% above, 5 days. Prices are Binance last trades at 05:36 UTC, read through CoinGecko.
- **LUNAUSDT** at 0.02686. Why: volume 12.7x its 30-day average, +8.2% over 7 days.
  What kills it: 0.02417. It was already down 6.0% over 24h. No unlock found (dropstab shows vesting finished).
- **RESOLVUSDT** at 0.00888. Why: volume 10.2x, +5.5% over 7 days.
  What kills it: 0.00799. It was already down 16.6% over 24h. An unlock of 2.67% of supply is due about 2026-12-27, the last day of the bet. Search results also say Binance put it on its Monitoring Tag (delisting risk) list in April 2026.
- **PHAUSDT** at 0.0266. Why: volume 8.6x, +12.8% over 7 days.
  What kills it: 0.0239. No unlock found, but I couldn't open any unlock tracker for it, so one can't be ruled out.

The 7-day gains come from the shortlist, taken about 20 hours before these prices. The rule doesn't let me drop a coin because it has fallen since.

## Momentum candidates
| Rank | Coin | volume_vs_30d | price_7d_pct | Outcome |
|---|---|---:|---:|---|
| 1 | LUNAUSDT | 12.7 | 8.2 | card |
| 2 | RESOLVUSDT | 10.2 | 5.5 | card |
| 3 | PHAUSDT | 8.6 | 12.8 | card |
| 4 | FRAXUSDT | 7.8 | 153.7 | not reached, 3 cards already made |
| 5 | DODOUSDT | 5.8 | 13.3 | not reached, 3 cards already made |

## Rejected catalyst ideas
- **Lido (LDO)**: a vote on 2027 funding and easier buybacks was due to close Dec 21. I found no result, the final buyback terms need another vote with no date, and it is already public. I can't name what the crowd is missing.
- **Cronos (CRO)**: the vote to burn 50B CRO closed Dec 17. I found no result, and I didn't check for a Binance USDT pair.
- **LayerZero (ZRO)**: I couldn't confirm any fee vote dated December 2026.
- **Unlocks, Dec 22-28**: I found no reliable 2026 list. The one article covering those dates appears to be from 2025.

## Learned from feedback
- In the 3 newest files (Dec 17, 18, 20), 8 of 9 cards were refused because the price moved more than 2% before the Mac checked. Only ARK passed.
- The delay looks like the main cause: the Dec 20 cards were priced at 05:36 UTC on Dec 20 and checked at 09:40 UTC on Dec 21, about 28 hours later. Fresher prices from me can't fix that. Running the Mac check soon after this file arrives (about 05:40 UTC) would give cards a better chance.

## Sources
Opened: api.coingecko.com (tickers and simple/price), binance.com/en/support/announcement/list/161 and /list/48, dropstab.com (terra2 and resolv-labs vesting), coinmarketcap.com/cmc-ai/lido-dao/latest-updates.
Search results only, not opened: the RESOLV Monitoring Tag, CRO and ZRO items.
Blocked or not found: tokenomist.ai, defillama.com, beincrypto.com, coinlaunch.space, app.tokenomics.com, dropstab's PHA page.
