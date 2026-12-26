---
trade: 99
run: 2
symbol: "GOOSE"
name: "Goose in a raincoat"
contract: "0xd1917F6e46367aC81E87778Cc97b5b43add56B4b"
pair: "0xb81e025ab8bef5604cd7bcef14f39fc5d940846a7e5f4be376f33cc9d9a64317"
result: "win"
pnl_usd: 64.114531
pnl_pct: 29.673037
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.943e-04; price 1.549e-04) | TP1 leg: sold 50% at 1.304e-04 for $128.12 (P&L $+20.09); total trade P&L $+64.11"
entry_time: "2026-12-21T19:38:01-05:00"
exit_time: "2026-12-21T19:44:12.617214-05:00"
entry_price: 0.000109
exit_price: 0.000154
usd_in: 216.07
hold_time: "6m 11s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 43213.89
peak_price: 0.000194
max_drawdown_pct: -20.278534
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
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T99 GOOSE

Coin: [[GOOSE-d1916b4b]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +29.67% ($+64.1145)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +54.14% (need +50..+300), 1h +1603% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.52 (need >=0.82)
- [[Rule F3]] **PASS**: liq $43,214 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 106/50=2.12 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001015->0.0001076 (+6.0%, need -5%..+10%), liq $43,214->$44,672 (+3.4%, need >=-5%), 5m +63.38% (need +50..+300), buys/sells 111/52=2.13 (need >=2)
- [[Rule b]] **PASS**: score 14.76 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1603% 5m +54.14%, 1h buys/sells 106/50, vol1h/liq 1.52, score 14.76; smart wallets None (log only, bot group excluded; bot-router wallets None); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $216.07 (1% of $43,214 liq = $432.14, cap 5% eq $527.64, 95% cash $9,907.76; binding: 1% liq; x0.5 young pool <1h (age 6m) from $432.14); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +54.14% (need +50..+300), 1h +1603% (need <= +3500); F2 PASS vol1h/liq 1.52 (need >=0.82); F3 PASS liq $43,214 (need >=$20k); F4 PASS buys/sells 106/50=2.12 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001015->0.0001076 (+6.0%, need -5%..+10%), liq $43,214->$44,672 (+3.4%, need >=-5%), 5m +63.38% (need +50..+300), buys/sells 111/52=2.13 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.943e-04; price 1.549e-04) | TP1 leg: sold 50% at 1.304e-04 for $128.12 (P&L $+20.09); total trade P&L $+64.11

## Mistake
None (win +29.7%, $+64.11): Trailing stop hit (runner 15% below peak 1.943e-04; price 1.549e-04) | TP1 leg: sold 50% at 1.304e-04 for $128.12 (P&L $+20.09); total trade P&L $+64.11. trail exit -20.3% from peak 0.0001943 (peak +77.6% vs entry)

## Lesson
What worked: entry score 14.76, liq $43,214; 5m +54.14% / 1h +1603%; vol1h/liq 1.52; 1h buys/sells 106/50; held 6m 11s; trail exit -20.3% from peak 0.0001943 (peak +77.6% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xb81e025ab8bef5604cd7bcef14f39fc5d940846a7e5f4be376f33cc9d9a64317
