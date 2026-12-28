---
trade: 54
run: 2
symbol: "パンチ"
name: "Justice for punch"
contract: "0x8793479fCf2161Ce5b4a3Dc253A36A1F919d82f6"
pair: "0xe6d22757d652d1c1adb5296452b2acde667b541408186c23f8bce7d29340c308"
result: "loss"
pnl_usd: -20.598847
pnl_pct: -7.696188
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 1.585e-04 <= stop 1.588e-04)"
entry_time: "2026-12-11T03:43:10-05:00"
exit_time: "2026-12-11T03:43:33.360549-05:00"
entry_price: 0.000171
exit_price: 0.000158
usd_in: 267.65
hold_time: "0m 23s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 78789.5
peak_price: 0.000171
max_drawdown_pct: -7.207319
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
smart_wallet_count: 3
smart_wallets: ["0xc82d47c3b594c44f8d8bfc4d128730ef9b986099", "0x16a6056c9b9941a5bb17dbc731c31d2ee0537a5c", "0xfeedbf9b9c6fa0b17de080975e46c305b330db1c"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T54 coin

Coin: [[coin-879382f6]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -7.70% ($-20.5988)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +222% (need +50..+300), 1h +936% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] **PASS**: liq $78,790 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 133/54=2.46 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001502->0.0001637 (+9.0%, need -5%..+10%), liq $78,790->$82,916 (+5.2%, need >=-5%), 5m +251% (need +50..+300), buys/sells 138/56=2.46 (need >=2)
- [[Rule b]] **PASS**: score 14.97 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 3 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +936% 5m +222%, 1h buys/sells 133/54, vol1h/liq 1.05, score 14.97; smart wallets 3 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $267.65 (1% of $78,790 liq = $787.89, cap 5% eq $535.30, 95% cash $10,170.76; binding: cap 5% eq; x0.5 young pool <1h (age 6m) from $535.30); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +222% (need +50..+300), 1h +936% (need <= +3500); F2 PASS vol1h/liq 1.05 (need >=0.82); F3 PASS liq $78,790 (need >=$20k); F4 PASS buys/sells 133/54=2.46 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001502->0.0001637 (+9.0%, need -5%..+10%), liq $78,790->$82,916 (+5.2%, need >=-5%), 5m +251% (need +50..+300), buys/sells 138/56=2.46 (need >=2)

## Exit
Stop-loss hit (price 1.585e-04 <= stop 1.588e-04)

## Mistake
Loss -7.7% ($-20.60): Stop-loss hit (price 1.585e-04 <= stop 1.588e-04). stop gap: market 0.0001585 was 0.2% below the stop 0.0001588; filled -7.7% vs planned -10%. Entry facts: entry score 14.97, liq $78,790; 5m +222% / 1h +936%; vol1h/liq 1.05; 1h buys/sells 133/54; held 0m 23s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xe6d22757d652d1c1adb5296452b2acde667b541408186c23f8bce7d29340c308
