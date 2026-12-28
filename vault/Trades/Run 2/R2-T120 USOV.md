---
trade: 120
run: 2
symbol: "USOV"
name: "USOV🔥"
contract: "0x0484d4419C848ccaabfc7A82b9e24352AB5E7708"
pair: "0x825e4ac4cbc2394b673701dc72af05c708b8ef60d1efca8cb63aadb72fd7bc11"
result: "win"
pnl_usd: 29.12769
pnl_pct: 29.002977
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 9.750e-05; price 7.444e-05) | TP1 leg: sold 50% at 6.292e-05 for $59.37 (P&L $+9.15); total trade P&L $+29.13"
entry_time: "2026-12-27T17:25:23-05:00"
exit_time: "2026-12-27T17:29:23.970683-05:00"
entry_price: 5.3e-05
exit_price: 7.4e-05
usd_in: 100.43
hold_time: "4m 00s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 40172.24
peak_price: 9.8e-05
max_drawdown_pct: -23.657008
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
# R2-T120 USOV

Coin: [[USOV-04847708]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +29.00% ($+29.1277)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] **PASS**: liq $40,172 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 69/28=2.46 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.939e-05->5.138e-05 (+4.0%, need -5%..+10%), liq $40,172->$41,261 (+2.7%, need >=-5%), 5m +222% (need +50..+300), buys/sells 74/34=2.18 (need >=2)
- [[Rule b]] **PASS**: score 14.82 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +210% 5m +210%, 1h buys/sells 69/28, vol1h/liq 0.90, score 14.82; smart wallets None (log only, bot group excluded; bot-router wallets None); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $200.86 (1% of $40,172 liq = $401.72, cap 5% eq $529.35, 95% cash $10,057.60; binding: 1% liq; x0.5 young pool <1h (age 7m) from $401.72); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +210% (need +50..+300), 1h +210% (need <= +3500); F2 PASS vol1h/liq 0.90 (need >=0.82); F3 PASS liq $40,172 (need >=$20k); F4 PASS buys/sells 69/28=2.46 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.939e-05->5.138e-05 (+4.0%, need -5%..+10%), liq $40,172->$41,261 (+2.7%, need >=-5%), 5m +222% (need +50..+300), buys/sells 74/34=2.18 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 9.750e-05; price 7.444e-05) | TP1 leg: sold 50% at 6.292e-05 for $59.37 (P&L $+9.15); total trade P&L $+29.13

## Mistake
None (win +29.0%, $+29.13): Trailing stop hit (runner 15% below peak 9.750e-05; price 7.444e-05) | TP1 leg: sold 50% at 6.292e-05 for $59.37 (P&L $+9.15); total trade P&L $+29.13. trail exit -23.7% from peak 9.75e-05 (peak +83.6% vs entry)

## Lesson
What worked: entry score 14.82, liq $40,172; 5m +210% / 1h +210%; vol1h/liq 0.9; 1h buys/sells 69/28; held 4m 00s; trail exit -23.7% from peak 9.75e-05 (peak +83.6% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x825e4ac4cbc2394b673701dc72af05c708b8ef60d1efca8cb63aadb72fd7bc11
