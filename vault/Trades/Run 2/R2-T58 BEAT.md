---
trade: 58
run: 2
symbol: "BEAT"
name: "Heartbeat"
contract: "0xb200000000000000000000533830274cB35aE087"
pair: "0x51873a356a850e09b9b044d450abe9c5f0119f8a32cd49edf100f8d57e7e40bd"
result: "win"
pnl_usd: 40.692421
pnl_pct: 17.481815
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 9.825e-05; price 8.209e-05) | TP1 leg: sold 50% at 8.394e-05 for $138.26 (P&L $+21.88); total trade P&L $+40.69"
entry_time: "2026-12-12T01:44:46-05:00"
exit_time: "2026-12-12T01:51:44.517353-05:00"
entry_price: 7e-05
exit_price: 8.2e-05
usd_in: 232.77
hold_time: "6m 58s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 46554.16
peak_price: 9.8e-05
max_drawdown_pct: -16.446396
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
smart_wallet_count: 8
smart_wallets: ["0xf504d52e00cacf997482955971246c67cb8ab2dc", "0xd202aa1c878e5e4b722831c5892655fe20514205", "0xba6ca46248ccf860bbd60eff9c9c2bd1ecf1e9bb", "0xa4a5fc8f7e7d2560742a8fc6dbce4123c5d2dd30", "0x7bac3775b12b54047e6ea0ce8b561fb13986a690", "0x5f2d6d62cc7c075eba67f3511cf9ddf2e7fa71f7", "0x0cbae825ed1673bea739fb66e5f15562fdaba375", "0x6dcf26674ca82776cbe3fd3246d075b987df4a91"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T58 BEAT

Coin: [[BEAT-b200e087]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +17.48% ($+40.6924)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +132% (need +50..+300), 1h +338% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] **PASS**: liq $46,554 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 89/41=2.17 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.396e-05->6.896e-05 (+7.8%, need -5%..+10%), liq $46,554->$48,886 (+5.0%, need >=-5%), 5m +150% (need +50..+300), buys/sells 93/43=2.16 (need >=2)
- [[Rule b]] **PASS**: score 14.35 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 8 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +338% 5m +132%, 1h buys/sells 89/41, vol1h/liq 1.01, score 14.35; smart wallets 8 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $232.77 (1% of $46,554 liq = $465.54, cap 5% eq $532.77, 95% cash $10,122.72; binding: 1% liq; x0.5 young pool <1h (age 5m) from $465.54); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +132% (need +50..+300), 1h +338% (need <= +3500); F2 PASS vol1h/liq 1.01 (need >=0.82); F3 PASS liq $46,554 (need >=$20k); F4 PASS buys/sells 89/41=2.17 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.396e-05->6.896e-05 (+7.8%, need -5%..+10%), liq $46,554->$48,886 (+5.0%, need >=-5%), 5m +150% (need +50..+300), buys/sells 93/43=2.16 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 9.825e-05; price 8.209e-05) | TP1 leg: sold 50% at 8.394e-05 for $138.26 (P&L $+21.88); total trade P&L $+40.69

## Mistake
None (win +17.5%, $+40.69): Trailing stop hit (runner 15% below peak 9.825e-05; price 8.209e-05) | TP1 leg: sold 50% at 8.394e-05 for $138.26 (P&L $+21.88); total trade P&L $+40.69. trail exit -16.4% from peak 9.825e-05 (peak +39.6% vs entry)

## Lesson
What worked: entry score 14.35, liq $46,554; 5m +132% / 1h +338%; vol1h/liq 1.01; 1h buys/sells 89/41; held 6m 58s; trail exit -16.4% from peak 9.825e-05 (peak +39.6% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x51873a356a850e09b9b044d450abe9c5f0119f8a32cd49edf100f8d57e7e40bd
