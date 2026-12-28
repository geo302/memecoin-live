---
trade: 106
run: 2
symbol: "Bcash"
name: "Bcash"
contract: "0xB2000000000000000000009cD0ca9d9C19b1aA01"
pair: "0xd8145039557bdbced55764e0bce67bee689adfbdecdbddad8d0c3d05be8feb8b"
result: "loss"
pnl_usd: -16.937608
pnl_pct: -15.987925
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 3.358e-05 <= stop 3.649e-05)"
entry_time: "2026-12-22T17:07:47-05:00"
exit_time: "2026-12-22T17:07:59.494371-05:00"
entry_price: 3.9e-05
exit_price: 3.3e-05
usd_in: 105.94
hold_time: "0m 12s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 21187.59
peak_price: 4.3e-05
max_drawdown_pct: -21.142306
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
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T106 Bcash

Coin: [[Bcash-b200aa01]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -15.99% ($-16.9376)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +66.54% (need +50..+300), 1h +564% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 2.99 (need >=0.82)
- [[Rule F3]] **PASS**: liq $21,188 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 422/204=2.07 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 3.842e-05->3.859e-05 (+0.4%, need -5%..+10%), liq $21,188->$21,233 (+0.2%, need >=-5%), 5m +67.28% (need +50..+300), buys/sells 431/208=2.07 (need >=2)
- [[Rule b]] **PASS**: score 16.13 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +564% 5m +66.54%, 1h buys/sells 422/204, vol1h/liq 2.99, score 16.13; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $105.94 (1% of $21,188 liq = $211.88, cap 5% eq $528.09, 95% cash $10,033.76; binding: 1% liq; x0.5 young pool <1h (age 17m) from $211.88); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +66.54% (need +50..+300), 1h +564% (need <= +3500); F2 PASS vol1h/liq 2.99 (need >=0.82); F3 PASS liq $21,188 (need >=$20k); F4 PASS buys/sells 422/204=2.07 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 3.842e-05->3.859e-05 (+0.4%, need -5%..+10%), liq $21,188->$21,233 (+0.2%, need >=-5%), 5m +67.28% (need +50..+300), buys/sells 431/208=2.07 (need >=2)

## Exit
Stop-loss hit (price 3.358e-05 <= stop 3.649e-05)

## Mistake
Loss -16.0% ($-16.94): Stop-loss hit (price 3.358e-05 <= stop 3.649e-05). stop gap: market 3.358e-05 was 8.0% below the stop 3.649e-05; filled -16.0% vs planned -10%. Entry facts: entry score 16.13, liq $21,188; 5m +66.54% / 1h +564%; vol1h/liq 2.99; 1h buys/sells 422/204; held 0m 12s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xd8145039557bdbced55764e0bce67bee689adfbdecdbddad8d0c3d05be8feb8b
