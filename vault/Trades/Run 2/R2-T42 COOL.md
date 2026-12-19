---
trade: 42
run: 2
symbol: "COOL"
name: "Cool Project"
contract: "0x18238e9caA921C05f17A1fEE334B9f0774C0346E"
pair: "0x7fb64fcc0c04a5e305c5d13fff10d05611fb8fb2cda597dfdcef6ca54e582fd9"
result: "win"
pnl_usd: 27.506794
pnl_pct: 25.700078
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 5.313e-05; price 4.355e-05) | TP1 leg: sold 50% at 3.908e-05 for $63.66 (P&L $+10.15); total trade P&L $+27.51"
entry_time: "2026-12-07T16:24:46-05:00"
exit_time: "2026-12-07T16:27:28.158215-05:00"
entry_price: 3.3e-05
exit_price: 4.3e-05
usd_in: 107.03
hold_time: "2m 42s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 21404.51
peak_price: 5.3e-05
max_drawdown_pct: -18.031013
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
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T42 COOL

Coin: [[COOL-1823346e]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +25.70% ($+27.5068)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +91.35% (need +50..+300), 1h +580% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] **PASS**: liq $21,405 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 93/36=2.58 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.453e-05->3.305e-05 (-4.3%, need -5%..+10%), liq $21,405->$20,833 (-2.7%, need >=-5%), 5m +83.15% (need +50..+300), buys/sells 94/37=2.54 (need >=2)
- [[Rule b]] **PASS**: score 15.1 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +580% 5m +91.35%, 1h buys/sells 93/36, vol1h/liq 0.93, score 15.1; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $107.03 (1% of $21,405 liq = $214.05, cap 5% eq $526.37, 95% cash $10,001.05; binding: 1% liq; x0.5 young pool <1h (age 6m) from $214.05); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +91.35% (need +50..+300), 1h +580% (need <= +3500); F2 PASS vol1h/liq 0.93 (need >=0.82); F3 PASS liq $21,405 (need >=$20k); F4 PASS buys/sells 93/36=2.58 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.453e-05->3.305e-05 (-4.3%, need -5%..+10%), liq $21,405->$20,833 (-2.7%, need >=-5%), 5m +83.15% (need +50..+300), buys/sells 94/37=2.54 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 5.313e-05; price 4.355e-05) | TP1 leg: sold 50% at 3.908e-05 for $63.66 (P&L $+10.15); total trade P&L $+27.51

## Mistake
None (win +25.7%, $+27.51): Trailing stop hit (runner 15% below peak 5.313e-05; price 4.355e-05) | TP1 leg: sold 50% at 3.908e-05 for $63.66 (P&L $+10.15); total trade P&L $+27.51. trail exit -18.0% from peak 5.313e-05 (peak +62.4% vs entry)

## Lesson
What worked: entry score 15.1, liq $21,405; 5m +91.35% / 1h +580%; vol1h/liq 0.93; 1h buys/sells 93/36; held 2m 42s; trail exit -18.0% from peak 5.313e-05 (peak +62.4% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x7fb64fcc0c04a5e305c5d13fff10d05611fb8fb2cda597dfdcef6ca54e582fd9
