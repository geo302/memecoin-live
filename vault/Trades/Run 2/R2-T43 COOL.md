---
trade: 43
run: 2
symbol: "COOL"
name: "Cool Project"
contract: "0x18238e9caA921C05f17A1fEE334B9f0774C0346E"
pair: "0x7fb64fcc0c04a5e305c5d13fff10d05611fb8fb2cda597dfdcef6ca54e582fd9"
result: "win"
pnl_usd: 12.910282
pnl_pct: 9.494949
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 5.152e-05 <= stop 5.226e-05 = entry +2%, armed 16:28:48, runner after TP1) | TP1 leg: sold 50% at 6.120e-05 for $80.83 (P&L $+12.85); total trade P&L $+12.91"
entry_time: "2026-12-07T16:28:30-05:00"
exit_time: "2026-12-07T16:29:29.487834-05:00"
entry_price: 5.1e-05
exit_price: 5.1e-05
usd_in: 135.97
hold_time: "0m 59s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 27193.85
peak_price: 6.3e-05
max_drawdown_pct: -17.981846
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
# R2-T43 COOL

Coin: [[COOL-1823346e]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +9.49% ($+12.9103)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +95.95% (need +50..+300), 1h +908% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.18 (need >=0.82)
- [[Rule F3]] **PASS**: liq $27,194 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 123/55=2.24 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 5.121e-05->5.23e-05 (+2.1%, need -5%..+10%), liq $27,194->$27,532 (+1.2%, need >=-5%), 5m +57.35% (need +50..+300), buys/sells 124/56=2.21 (need >=2)
- [[Rule b]] **PASS**: score 14.65 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +908% 5m +95.95%, 1h buys/sells 123/55, vol1h/liq 1.18, score 14.65; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $135.97 (1% of $27,194 liq = $271.94, cap 5% eq $527.75, 95% cash $10,027.19; binding: 1% liq; x0.5 young pool <1h (age 10m) from $271.94); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +95.95% (need +50..+300), 1h +908% (need <= +3500); F2 PASS vol1h/liq 1.18 (need >=0.82); F3 PASS liq $27,194 (need >=$20k); F4 PASS buys/sells 123/55=2.24 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 5.121e-05->5.23e-05 (+2.1%, need -5%..+10%), liq $27,194->$27,532 (+1.2%, need >=-5%), 5m +57.35% (need +50..+300), buys/sells 124/56=2.21 (need >=2)

## Exit
Breakeven stop hit (price 5.152e-05 <= stop 5.226e-05 = entry +2%, armed 16:28:48, runner after TP1) | TP1 leg: sold 50% at 6.120e-05 for $80.83 (P&L $+12.85); total trade P&L $+12.91

## Mistake
None (win +9.5%, $+12.91): Breakeven stop hit (price 5.152e-05 <= stop 5.226e-05 = entry +2%, armed 16:28:48, runner after TP1) | TP1 leg: sold 50% at 6.120e-05 for $80.83 (P&L $+12.85); total trade P&L $+12.91. stop gap: market 5.152e-05 was 1.4% below the stop 5.226e-05; filled +9.5% vs planned -10%; re-entry: same contract as #42 closed 1 min earlier (win)

## Lesson
What worked: entry score 14.65, liq $27,194; 5m +95.95% / 1h +908%; vol1h/liq 1.18; 1h buys/sells 123/55; held 0m 59s; stop gap: market 5.152e-05 was 1.4% below the stop 5.226e-05; filled +9.5% vs planned -10%; re-entry: same contract as #42 closed 1 min earlier (win). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x7fb64fcc0c04a5e305c5d13fff10d05611fb8fb2cda597dfdcef6ca54e582fd9
