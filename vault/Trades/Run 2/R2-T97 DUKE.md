---
trade: 97
run: 2
symbol: "DUKE"
name: "duke"
contract: "0x6f152FC6208484DEC6Be3f3B934C2d3Ecf75DF0c"
pair: "0x448801e7c674264f60103b77d695b0315ef01f932aa00241b540683c51212131"
result: "loss"
pnl_usd: -10.573293
pnl_pct: -18.750297
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 2.078e-05 <= stop 2.369e-05)"
entry_time: "2026-12-21T16:04:46-05:00"
exit_time: "2026-12-21T16:04:49.426475-05:00"
entry_price: 2.5e-05
exit_price: 2.1e-05
usd_in: 56.39
hold_time: "0m 03s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 22554.86
peak_price: 2.5e-05
max_drawdown_pct: -18.450998
checks_source: "live entry checks"
check_F1: "PASS"
check_F2: "PASS"
check_F3: "PASS"
check_F4: "PASS"
check_F5: "PASS"
check_F7: "PASS"
check_F8: "PASS"
check_b: "PASS"
check_WP: "PASS"
f7_status: "PASS"
f7_reasons: []
smart_wallet_count: null
smart_wallets: []
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T97 DUKE

Coin: [[DUKE-6f15df0c]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -18.75% ($-10.5733)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +258% (need +50..+300), 1h +258% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] **PASS**: liq $22,555 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 58/26=2.23 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.896e-05->3.083e-05 (+6.5%, need -5%..+10%), liq $22,555->$23,540 (+4.4%, need >=-5%), 5m +281% (need +50..+300), buys/sells 65/31=2.10 (need >=2)
- [[Rule b]] **PASS**: score 14.33 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +258% 5m +258%, 1h buys/sells 58/26, vol1h/liq 0.87, score 14.33; smart wallets None (log only, bot group excluded; bot-router wallets None); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $112.78 (1% of $22,555 liq = $225.55, cap 5% eq $527.77, 95% cash $10,027.56; binding: 1% liq; x0.5 young pool <1h (age 4m) from $225.55); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +258% (need +50..+300), 1h +258% (need <= +3500); F2 PASS vol1h/liq 0.87 (need >=0.82); F3 PASS liq $22,555 (need >=$20k); F4 PASS buys/sells 58/26=2.23 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.896e-05->3.083e-05 (+6.5%, need -5%..+10%), liq $22,555->$23,540 (+4.4%, need >=-5%), 5m +281% (need +50..+300), buys/sells 65/31=2.10 (need >=2)

## Exit
Stop-loss hit (price 2.078e-05 <= stop 2.369e-05)

## Mistake
Loss -18.8% ($-10.57): Stop-loss hit (price 2.078e-05 <= stop 2.369e-05). stop gap: market 2.078e-05 was 12.3% below the stop 2.369e-05; filled -18.8% vs planned -10%. Entry facts: entry score 14.33, liq $22,555; 5m +258% / 1h +258%; vol1h/liq 0.87; 1h buys/sells 58/26; held 0m 03s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x448801e7c674264f60103b77d695b0315ef01f932aa00241b540683c51212131
