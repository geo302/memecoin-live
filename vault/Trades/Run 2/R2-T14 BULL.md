---
trade: 14
run: 2
symbol: "BULL"
name: "blue bull"
contract: "0x33151997f578637ebFfC56596e9Ada1a60FEC1ED"
pair: "0xc686a4ed1c9a5b23a64f39973a541430d305b368a2493a259452e20d1752a8b1"
result: "win"
pnl_usd: 36.254693
pnl_pct: 19.625774
exit_type: "TP"
exit_reason: "Take-profit hit (price 8.971e-05 >= target 8.917e-05)"
entry_time: "2026-11-29T13:21:50-05:00"
exit_time: "2026-11-29T13:28:08.579901-05:00"
entry_price: 7.4e-05
exit_price: 8.9e-05
usd_in: 184.73
hold_time: "6m 18s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 36946.49
peak_price: 9e-05
max_drawdown_pct: -7.838923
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
tags: ["trade", "run2", "win", "exit/tp"]
---
# R2-T14 BULL

Coin: [[BULL-3315c1ed]]  ·  Exit: [[Exit TP]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +19.63% ($+36.2547)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +54.1% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 1.40 (need >=0.82)
- [[Rule F3]] **PASS**: liq $36,946 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 91/40=2.27 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.126e-05->7.126e-05 (+0.0%, need -5%..+10%), liq $36,946->$36,946 (+0.0%, need >=-5%), 5m +54.1% (need +50..+150), buys/sells 91/40=2.27 (need >=2)
- [[Rule b]] **PASS**: score 14.95 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +973% 5m +54.1%, 1h buys/sells 91/40, vol1h/liq 1.40, score 14.95; smart wallets 0 (log only); pattern plan SL -10% TP +20% full sell, no trail, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_trial_v1); size $184.73 (1% of $36,946 liq = $369.46, cap 5% eq $526.21, 95% cash $9,997.96; binding: 1% liq; x0.5 young pool <1h (age 6m) from $369.46); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +54.1% (need +50..+150); F2 PASS vol1h/liq 1.40 (need >=0.82); F3 PASS liq $36,946 (need >=$30k); F4 PASS buys/sells 91/40=2.27 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.126e-05->7.126e-05 (+0.0%, need -5%..+10%), liq $36,946->$36,946 (+0.0%, need >=-5%), 5m +54.1% (need +50..+150), buys/sells 91/40=2.27 (need >=2)

## Exit
Take-profit hit (price 8.971e-05 >= target 8.917e-05)

## Mistake
None (win +19.6%, $+36.25): Take-profit hit (price 8.971e-05 >= target 8.917e-05). TP hit, peak +20.7%

## Lesson
What worked: entry score 14.95, liq $36,946; 5m +54.1% / 1h +973%; vol1h/liq 1.4; 1h buys/sells 91/40; held 6m 18s; TP hit, peak +20.7%. Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xc686a4ed1c9a5b23a64f39973a541430d305b368a2493a259452e20d1752a8b1
