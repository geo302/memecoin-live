---
trade: 26
run: 2
symbol: "CAR"
name: "American Crypto Reserve"
contract: "0x45ca9c328A31E31F24f86882b403Af9A5cd9D1cf"
pair: "0xb0c99a5939e95f7a71600807db632a8816ef5b05538e9630170b27309ba6ff48"
result: "win"
pnl_usd: 99.490689
pnl_pct: 48.798651
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.735e-04; price 1.422e-04) | TP1 leg: sold 50% at 1.240e-04 for $141.36 (P&L $+39.42); total trade P&L $+99.49"
entry_time: "2026-12-03T22:42:34-05:00"
exit_time: "2026-12-03T22:57:16.233269-05:00"
entry_price: 8.9e-05
exit_price: 0.000141
usd_in: 203.88
hold_time: "14m 42s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 40775.1
peak_price: 0.000174
max_drawdown_pct: -18.039493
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
# R2-T26 CAR

Coin: [[CAR-45cad1cf]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +48.80% ($+99.4907)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +84% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 1.25 (need >=0.82)
- [[Rule F3]] **PASS**: liq $40,775 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 92/43=2.14 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 8.692e-05->8.692e-05 (+0.0%, need -5%..+10%), liq $40,775->$40,775 (+0.0%, need >=-5%), 5m +84.02% (need +50..+150), buys/sells 92/43=2.14 (need >=2)
- [[Rule b]] **PASS**: score 14.52 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1255% 5m +84%, 1h buys/sells 92/43, vol1h/liq 1.25, score 14.52; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $203.88 (1% of $40,775 liq = $407.75, cap 5% eq $534.30, 95% cash $10,151.70; binding: 1% liq; x0.5 young pool <1h (age 6m) from $407.75); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +84% (need +50..+150); F2 PASS vol1h/liq 1.25 (need >=0.82); F3 PASS liq $40,775 (need >=$30k); F4 PASS buys/sells 92/43=2.14 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 8.692e-05->8.692e-05 (+0.0%, need -5%..+10%), liq $40,775->$40,775 (+0.0%, need >=-5%), 5m +84.02% (need +50..+150), buys/sells 92/43=2.14 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.735e-04; price 1.422e-04) | TP1 leg: sold 50% at 1.240e-04 for $141.36 (P&L $+39.42); total trade P&L $+99.49

## Mistake
None (win +48.8%, $+99.49): Trailing stop hit (runner 15% below peak 1.735e-04; price 1.422e-04) | TP1 leg: sold 50% at 1.240e-04 for $141.36 (P&L $+39.42); total trade P&L $+99.49. trail exit -18.0% from peak 0.0001735 (peak +95.0% vs entry)

## Lesson
What worked: entry score 14.52, liq $40,775; 5m +84% / 1h +1255%; vol1h/liq 1.25; 1h buys/sells 92/43; held 14m 42s; trail exit -18.0% from peak 0.0001735 (peak +95.0% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xb0c99a5939e95f7a71600807db632a8816ef5b05538e9630170b27309ba6ff48
