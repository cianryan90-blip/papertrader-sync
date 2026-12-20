# Analyst note, 2026-12-20 (Dublin)

**Cards today: 3 momentum (MMT, VIRTUAL, LISTA), 0 catalyst.** File: inbox/claude_2026-12-20.json

## What I checked
- status/latest.md (2026-12-20 00:52 UTC): kill switch off, equity 50.00 USDT, no open or waiting bets, 0 graded.
- shortlist/latest.json: run_at 2026-12-19 18:45 UTC, about 11 hours old at 05:39 UTC, so **fresh**. It has 7 surges but no listings, halts, unlocks or red flags. Fear & Greed is 12 (Extreme Fear).
- Prices: Binance USDT last trades as relayed by the CoinGecko API tickers endpoint (exchange_ids=binance, all marked not stale, last trade 05:36:58 UTC), cross-checked with CoinGecko simple/price. The Binance API is blocked from the cloud.
- Binance delisting page (announcement list 161): there's no notice for MMT, VIRTUAL or LISTA. PNUT was delisted on Dec 16 (it's still in the shortlist, so the scout may have stale data). GLMR/GNS/HEI/MOVR go on Dec 22.
- Binance new listings page (list 48): there's no "Binance Will List" spot listing from Dec 15 to 20. The only additions are bStocks and TradFi perps.

## Cards
1. **MMTUSDT** @ 0.161: volume 6.1x its 30-day average, +62.8% over 7 days. Rule card: target 0.193, invalidation 0.145, 5 days. What kills it: a give-back after the big run (already −3.7% in 24h). The next unlock could not be confirmed (recorded as "none found"; search snippets hint at about 1.2% on 2027-01-04).
2. **VIRTUALUSDT** @ 0.3189: volume 5.3x, +22.3% over 7 days. Target 0.3827, invalidation 0.287. What kills it: the broad market selloff in Extreme Fear. dropstab tracks no future unlock.
3. **LISTAUSDT** @ 0.0955: volume 4.8x, +25.9% over 7 days. Target 0.1146, invalidation 0.086. What kills it: the **unlock due today** (about 1.07% of supply per dropstab). It's already −11% in 24h. It's recorded, not skipped, per the rule.

## Momentum candidates (rank order)
1. MMTUSDT: 6.1x, +62.8%. Became a card.
2. VIRTUALUSDT: 5.3x, +22.3%. Became a card.
3. LISTAUSDT: 4.8x, +25.9%. Became a card.

These didn't qualify because their 7-day change was negative: GALA (8.1x, −11.4%), PNUT (6.7x, −66.0%) and WOO (4.4x, −16.8%). FRAX didn't qualify because its volume was only 3.1x.

## Catalyst cards: none
There's no upcoming Binance spot listing, and the market is risk-off. I found no dated catalyst with a mechanism the crowd is missing that reaches 3:1.

## Feedback learned
- Dec 17 and Dec 18 refusals were almost all for price drift above 2%, because the Mac checked 6 to 10 hours after my check. Today I used the Binance last-trade price (not the CoinGecko average) so the starting point matches what the Mac sees. The cards still need checking soon, ideally before about 07:00 Dublin.
- Dec 16 refusal: the shortlist wasn't on the Mac. Today's cards copy the current shortlist run_at exactly.

## Sources opened
api.coingecko.com (tickers + simple/price), binance.com/en/support/announcement/list/161 and /list/48, dropstab.com (lista-dao and virtual-protocol vesting pages). These returned 403 or were blocked: tokenomist.ai, cryptorank.io, defillama.com, coinlaunch.space, bitrue.com and app.tokenomics.com, so the MMT unlock is unconfirmed.
