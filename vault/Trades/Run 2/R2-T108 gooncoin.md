---
trade: 108
run: 2
symbol: "gooncoin"
name: "gooncoin"
contract: "0xB200000000000000000000210eFC700c6bb7E401"
pair: "0xc1d9b643647fb1f89e25d76709f6fe491c80d659499c2e977548e7ecc77186c5"
result: "win"
pnl_usd: 4.929951
pnl_pct: 3.599555
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 6.377e-05 <= stop 7.245e-05 = entry +2%, armed 00:55:25, runner after TP1) | TP1 leg: sold 50% at 8.555e-05 for $81.29 (P&L $+12.81); total trade P&L $+4.93"
entry_time: "2026-12-23T00:55:12-05:00"
exit_time: "2026-12-23T00:56:53.819473-05:00"
entry_price: 7.1e-05
exit_price: 6.3e-05
usd_in: 136.96
hold_time: "1m 41s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 27391.95
peak_price: 8.7e-05
max_drawdown_pct: -26.448449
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
tags: ["trade", "run2", "win", "exit/breakeven"]
---
# R2-T108 gooncoin

Coin: [[gooncoin-b200e401]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +3.60% ($+4.9300)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +125% (need +50..+300), 1h +1026% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] **PASS**: liq $27,392 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 201/86=2.34 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.262e-05->6.561e-05 (+4.8%, need -5%..+10%), liq $27,392->$28,128 (+2.7%, need >=-5%), 5m +135% (need +50..+300), buys/sells 206/88=2.34 (need >=2)
- [[Rule b]] **PASS**: score 14.93 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1026% 5m +125%, 1h buys/sells 201/86, vol1h/liq 1.26, score 14.93; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $136.96 (1% of $27,392 liq = $273.92, cap 5% eq $529.74, 95% cash $10,065.07; binding: 1% liq; x0.5 young pool <1h (age 17m) from $273.92); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +125% (need +50..+300), 1h +1026% (need <= +3500); F2 PASS vol1h/liq 1.26 (need >=0.82); F3 PASS liq $27,392 (need >=$20k); F4 PASS buys/sells 201/86=2.34 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.262e-05->6.561e-05 (+4.8%, need -5%..+10%), liq $27,392->$28,128 (+2.7%, need >=-5%), 5m +135% (need +50..+300), buys/sells 206/88=2.34 (need >=2)

## Exit
Breakeven stop hit (price 6.377e-05 <= stop 7.245e-05 = entry +2%, armed 00:55:25, runner after TP1) | TP1 leg: sold 50% at 8.555e-05 for $81.29 (P&L $+12.81); total trade P&L $+4.93

## Mistake
None (win +3.6%, $+4.93): Breakeven stop hit (price 6.377e-05 <= stop 7.245e-05 = entry +2%, armed 00:55:25, runner after TP1) | TP1 leg: sold 50% at 8.555e-05 for $81.29 (P&L $+12.81); total trade P&L $+4.93. stop gap: market 6.377e-05 was 12.0% below the stop 7.245e-05; filled +3.6% vs planned -10%

## Lesson
What worked: entry score 14.93, liq $27,392; 5m +125% / 1h +1026%; vol1h/liq 1.26; 1h buys/sells 201/86; held 1m 41s; stop gap: market 6.377e-05 was 12.0% below the stop 7.245e-05; filled +3.6% vs planned -10%. Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xc1d9b643647fb1f89e25d76709f6fe491c80d659499c2e977548e7ecc77186c5
