# Analyst note, 2026-12-23 (Dublin)

**Cards today: 3 momentum (HOME, BMT, GTC), 0 catalyst.** File: inbox/claude_2026-12-23.json

## What I checked
- **status/latest.md** (2026-12-22 12:36 UTC): kill switch off, equity 50.00 USDT, no open, waiting or finished bets.
- **shortlist/latest.json**: run_at 2026-12-22 12:34 UTC, about 17 hours old. **Not stale**, so momentum cards are allowed. Fear & Greed is 12 (Extreme Fear). No new listings, unlocks or red flags; four halted coins (GLMR, GNS, HEI, MOVR).
- **Binance announcements**: the first page of the delisting list names none of the three coins. The first page of the listings list shows no new crypto spot listing since PREDICT (Dec 10-11), only stock tokens and futures.
- **Web searches** for unlocks, listings, upgrades and votes.

## Cards
All three follow the fixed rule: stop 10% below, target 20% above, 5 days. Prices are Binance last trades at about 05:36 UTC, read through CoinGecko.
- **HOMEUSDT** at 0.00719. Why: volume 23.2x its 30-day average, +106.5% over 7 days.
  What kills it: 0.00647. Search results put the jump down to leveraged futures and a short squeeze, not project news, so it could reverse quickly. An unlock of 1.95% of supply is due about 2027-01-10, after the bet ends.
- **BMTUSDT** at 0.01458. Why: volume 13.0x, +37.8% over 7 days.
  What kills it: 0.01312. It was already down 11.0% over 24h. A tiny unlock (0.03% of supply) is due about 2026-12-24. Sources disagree on the schedule: some show about 19M BMT monthly around the 11th.
- **GTCUSDT** at 0.09807. Why: volume 8.8x, +21.8% over 7 days.
  What kills it: 0.08826. CoinGecko showed it down between 7% and 12% over 24h (two readings a minute apart). No unlock found. A small treasury-transfer vote closes Dec 24.

The 7-day gains come from the shortlist, taken about 17 hours before these prices. The rule doesn't let me drop a coin because it has fallen since.

## Momentum candidates
| Rank | Coin | volume_vs_30d | price_7d_pct | Outcome |
|---|---|---:|---:|---|
| 1 | HOMEUSDT | 23.2 | 106.5 | card |
| 2 | BMTUSDT | 13.0 | 37.8 | card |
| 3 | GTCUSDT | 8.8 | 21.8 | card |
| 4 | KATUSDT | 6.0 | 4.7 | not reached, 3 cards already made |
| 5 | HUMAUSDT | 4.5 | 6.4 | not reached, 3 cards already made |

## Rejected catalyst ideas
- **Ethereum (ETH)**: search results say the Glamsterdam upgrade is set for 2027-01-26. It is widely reported, so I can't name what the crowd is missing, and the date still depends on testing.
- **Gitcoin (GTC)**: the vote closing Dec 24 only moves a small test amount between the project's own wallets. That is not a reason for a 3:1 move.
- **Defi App (HOME)**: search results mention revenue-funded buybacks, but no dated event and no evidence that they caused the rally.
- **Unlocks, Dec 21-27**: I found no reliable 2026 list. The articles covering those dates are from 2025.

## Learned from feedback
- In the 3 newest files (Dec 18, 20, 22), 8 of 9 cards were refused because the price moved more than 2% before the Mac checked. Only LUNA passed.
- Yesterday's cards were priced at about 05:36 UTC and checked at 12:34 UTC, about 7 hours later. I can't fix that gap from here. Running the Mac check soon after this file arrives (about 05:40 UTC) would give cards a better chance.

## Sources
Opened: api.coingecko.com (tickers and simple/price), binance.com/en/support/announcement/list/161 and /list/48, dropstab.com (home, bubblemaps and gitcoin vesting), coinmarketcap.com/cmc-ai/gitcoin/latest-updates.
Search results only, not opened: the HOME rally reports (KuCoin, blockchainmedia.id), the ETH upgrade date, the other BMT unlock schedules (coinlaunch.space, CoinGlass).
Blocked: cryptorank.io, the tokenomist.ai weekly digest, coinglass.com.
