---
trade: 23
run: 2
symbol: "DTCCT"
name: "DTCC TOKENIZATION"
contract: "0x0886eF0973e542a7176dAd63De56c91006Af4D1c"
pair: "0xd64912c0c8aa9b697776620fba48386bbbc3b235a3e50a9f6738230280089abc"
result: "win"
pnl_usd: 67.427325
pnl_pct: 30.799984
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.577e-04; price 1.287e-04) | TP1 leg: sold 50% at 1.166e-04 for $136.16 (P&L $+26.70); total trade P&L $+67.43"
entry_time: "2026-12-03T12:43:51-05:00"
exit_time: "2026-12-03T12:56:35.886026-05:00"
entry_price: 9.3e-05
exit_price: 0.000128
usd_in: 218.92
hold_time: "12m 44s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 43784.06
peak_price: 0.000158
max_drawdown_pct: -18.382676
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
# R2-T23 DTCCT

Coin: [[DTCCT-08864d1c]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +30.80% ($+67.4273)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +97.33% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 2.34 (need >=0.82)
- [[Rule F3]] **PASS**: liq $43,784 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 192/77=2.49 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 9.037e-05->9.268e-05 (+2.6%, need -5%..+10%), liq $43,784->$42,402 (-3.2%, need >=-5%), 5m +102% (need +50..+150), buys/sells 194/78=2.49 (need >=2)
- [[Rule b]] **PASS**: score 16.33 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1299% 5m +97.33%, 1h buys/sells 192/77, vol1h/liq 2.34, score 16.33; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $218.92 (1% of $43,784 liq = $437.84, cap 5% eq $527.04, 95% cash $10,013.82; binding: 1% liq; x0.5 young pool <1h (age 24m) from $437.84); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +97.33% (need +50..+150); F2 PASS vol1h/liq 2.34 (need >=0.82); F3 PASS liq $43,784 (need >=$30k); F4 PASS buys/sells 192/77=2.49 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 9.037e-05->9.268e-05 (+2.6%, need -5%..+10%), liq $43,784->$42,402 (-3.2%, need >=-5%), 5m +102% (need +50..+150), buys/sells 194/78=2.49 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.577e-04; price 1.287e-04) | TP1 leg: sold 50% at 1.166e-04 for $136.16 (P&L $+26.70); total trade P&L $+67.43

## Mistake
None (win +30.8%, $+67.43): Trailing stop hit (runner 15% below peak 1.577e-04; price 1.287e-04) | TP1 leg: sold 50% at 1.166e-04 for $136.16 (P&L $+26.70); total trade P&L $+67.43. trail exit -18.4% from peak 0.0001577 (peak +69.0% vs entry)

## Lesson
What worked: entry score 16.33, liq $43,784; 5m +97.33% / 1h +1299%; vol1h/liq 2.34; 1h buys/sells 192/77; held 12m 44s; trail exit -18.4% from peak 0.0001577 (peak +69.0% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xd64912c0c8aa9b697776620fba48386bbbc3b235a3e50a9f6738230280089abc
