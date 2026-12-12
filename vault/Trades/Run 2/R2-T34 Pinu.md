---
trade: 34
run: 2
symbol: "Pinu"
name: "Pinu"
contract: "0x5bAb1D745393f00343b4F9d3aFA287d4CeBE5B6a"
pair: "0xc6d9b1b8905893a8c4c42f812e9e1ac7f26d1e651342529045a530ecd9a284af"
result: "loss"
pnl_usd: -10.296275
pnl_pct: -8.411989
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 1.032e-04 <= stop 1.038e-04)"
entry_time: "2026-12-06T01:08:28-05:00"
exit_time: "2026-12-06T01:08:42.609715-05:00"
entry_price: 0.000112
exit_price: 0.000102
usd_in: 122.4
hold_time: "0m 14s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 24480.08
peak_price: 0.000112
max_drawdown_pct: -8.268058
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
smart_wallet_count: 0
smart_wallets: []
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T34 Pinu

Coin: [[Pinu-5bab5b6a]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -8.41% ($-10.2963)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +54.28% (need +50..+300)
- [[Rule F2]] **PASS**: vol1h/liq 5.89 (need >=0.82)
- [[Rule F3]] **PASS**: liq $24,480 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 417/194=2.15 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001201->0.0001197 (-0.3%, need -5%..+10%), liq $24,480->$24,437 (-0.2%, need >=-5%), 5m +60.95% (need +50..+300), buys/sells 427/202=2.11 (need >=2)
- [[Rule b]] **PASS**: score 16.3 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +8223% 5m +54.28%, 1h buys/sells 417/194, vol1h/liq 5.89, score 16.3; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $122.40 (1% of $24,480 liq = $244.80, cap 5% eq $524.05, 95% cash $9,957.01; binding: 1% liq; x0.5 young pool <1h (age 30m) from $244.80); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +54.28% (need +50..+300); F2 PASS vol1h/liq 5.89 (need >=0.82); F3 PASS liq $24,480 (need >=$20k); F4 PASS buys/sells 417/194=2.15 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001201->0.0001197 (-0.3%, need -5%..+10%), liq $24,480->$24,437 (-0.2%, need >=-5%), 5m +60.95% (need +50..+300), buys/sells 427/202=2.11 (need >=2)

## Exit
Stop-loss hit (price 1.032e-04 <= stop 1.038e-04)

## Mistake
Loss -8.4% ($-10.30): Stop-loss hit (price 1.032e-04 <= stop 1.038e-04). stop gap: market 0.0001032 was 0.6% below the stop 0.0001038; filled -8.4% vs planned -10%. Entry facts: entry score 16.3, liq $24,480; 5m +54.28% / 1h +8223%; vol1h/liq 5.89; 1h buys/sells 417/194; held 0m 14s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xc6d9b1b8905893a8c4c42f812e9e1ac7f26d1e651342529045a530ecd9a284af
