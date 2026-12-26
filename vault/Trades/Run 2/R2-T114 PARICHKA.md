---
trade: 114
run: 2
symbol: "PARICHKA"
name: "Parichka Coin"
contract: "0x17B5d4bbDd06B66B35BF67790dBD944f0863FFA7"
pair: "0xfc1e3dc0dac35b19761d1d5486e4e2104362af240ceea6605980dd15aad2e28d"
result: "win"
pnl_usd: 45.349067
pnl_pct: 67.594376
exit_type: "TP"
exit_reason: "Take-profit hit (runner hard TP: price 7.413e-05 >= target 6.996e-05 = +100%) | TP1 leg: sold 50% at 4.240e-05 for $40.61 (P&L $+7.06); total trade P&L $+45.35"
entry_time: "2026-12-24T13:45:28-05:00"
exit_time: "2026-12-24T13:47:12.177395-05:00"
entry_price: 3.5e-05
exit_price: 7.5e-05
usd_in: 67.09
hold_time: "1m 44s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 26836.76
peak_price: 7.4e-05
max_drawdown_pct: -13.294763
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
# R2-T114 PARICHKA

Coin: [[PARICHKA-17b5ffa7]]  ·  Exit: [[Exit TP]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +67.59% ($+45.3491)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +237% (need +50..+300), 1h +237% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.35 (need >=0.82)
- [[Rule F3]] **PASS**: liq $26,837 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 54/26=2.08 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 29s [fresh dexscreener pairs, cf MISS, try 1]: price 3.384e-05->3.669e-05 (+8.4%, need -5%..+10%), liq $26,837->$28,361 (+5.7%, need >=-5%), 5m +265% (need +50..+300), buys/sells 59/29=2.03 (need >=2)
- [[Rule b]] **PASS**: score 14.51 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +237% 5m +237%, 1h buys/sells 54/26, vol1h/liq 1.35, score 14.51; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $134.19 (1% of $26,837 liq = $268.37, cap 5% eq $529.06, 95% cash $10,052.18; binding: 1% liq; x0.5 young pool <1h (age 3m) from $268.37); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +237% (need +50..+300), 1h +237% (need <= +3500); F2 PASS vol1h/liq 1.35 (need >=0.82); F3 PASS liq $26,837 (need >=$20k); F4 PASS buys/sells 54/26=2.08 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 29s [fresh dexscreener pairs, cf MISS, try 1]: price 3.384e-05->3.669e-05 (+8.4%, need -5%..+10%), liq $26,837->$28,361 (+5.7%, need >=-5%), 5m +265% (need +50..+300), buys/sells 59/29=2.03 (need >=2)

## Exit
Take-profit hit (runner hard TP: price 7.413e-05 >= target 6.996e-05 = +100%) | TP1 leg: sold 50% at 4.240e-05 for $40.61 (P&L $+7.06); total trade P&L $+45.35

## Mistake
None (win +67.6%, $+45.35): Take-profit hit (runner hard TP: price 7.413e-05 >= target 6.996e-05 = +100%) | TP1 leg: sold 50% at 4.240e-05 for $40.61 (P&L $+7.06); total trade P&L $+45.35. TP filled at market +111.9% vs +25% target (price jumped between checks)

## Lesson
What worked: entry score 14.51, liq $26,837; 5m +237% / 1h +237%; vol1h/liq 1.35; 1h buys/sells 54/26; held 1m 44s; TP filled at market +111.9% vs +25% target (price jumped between checks). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xfc1e3dc0dac35b19761d1d5486e4e2104362af240ceea6605980dd15aad2e28d
