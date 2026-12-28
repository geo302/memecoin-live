---
trade: 51
run: 2
symbol: "ABR"
name: "American Bitcoin Reserve"
contract: "0x87d45e85b0E579525764C6A3aDd3c84E02b226B7"
pair: "0x21464abefb20b62a36cdc2420d894887f03ba848874edfd8b284d5ab4f3e2792"
result: "win"
pnl_usd: 22.375129
pnl_pct: 9.166754
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 7.634e-05 <= stop 7.722e-05 = entry +2%, armed 20:56:37, runner after TP1) | TP1 leg: sold 50% at 8.962e-05 for $143.89 (P&L $+21.85); total trade P&L $+22.38"
entry_time: "2026-12-10T20:56:03-05:00"
exit_time: "2026-12-10T21:08:21.626314-05:00"
entry_price: 7.6e-05
exit_price: 7.6e-05
usd_in: 244.09
hold_time: "12m 18s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 48817.08
peak_price: 9.3e-05
max_drawdown_pct: -17.796028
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
smart_wallet_count: 4
smart_wallets: ["0xf396cf6f84532e5effa5a3f32cc7fb7b5f5f5e50", "0x16a6056c9b9941a5bb17dbc731c31d2ee0537a5c", "0xfeedbf9b9c6fa0b17de080975e46c305b330db1c", "0x4a393cf2531e10ca4fed99c605b01ac5242b3128"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/breakeven"]
---
# R2-T51 ABR

Coin: [[ABR-87d426b7]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +9.17% ($+22.3751)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +217% (need +50..+300), 1h +375% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] **PASS**: liq $48,817 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 134/56=2.39 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.898e-05->7.461e-05 (+8.2%, need -5%..+10%), liq $48,817->$51,351 (+5.2%, need >=-5%), 5m +243% (need +50..+300), buys/sells 142/61=2.33 (need >=2)
- [[Rule b]] **PASS**: score 14.64 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 4 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +375% 5m +217%, 1h buys/sells 134/56, vol1h/liq 0.85, score 14.64; smart wallets 4 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $244.09 (1% of $48,817 liq = $488.17, cap 5% eq $534.18, 95% cash $10,149.46; binding: 1% liq; x0.5 young pool <1h (age 6m) from $488.17); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +217% (need +50..+300), 1h +375% (need <= +3500); F2 PASS vol1h/liq 0.85 (need >=0.82); F3 PASS liq $48,817 (need >=$20k); F4 PASS buys/sells 134/56=2.39 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.898e-05->7.461e-05 (+8.2%, need -5%..+10%), liq $48,817->$51,351 (+5.2%, need >=-5%), 5m +243% (need +50..+300), buys/sells 142/61=2.33 (need >=2)

## Exit
Breakeven stop hit (price 7.634e-05 <= stop 7.722e-05 = entry +2%, armed 20:56:37, runner after TP1) | TP1 leg: sold 50% at 8.962e-05 for $143.89 (P&L $+21.85); total trade P&L $+22.38

## Mistake
None (win +9.2%, $+22.38): Breakeven stop hit (price 7.634e-05 <= stop 7.722e-05 = entry +2%, armed 20:56:37, runner after TP1) | TP1 leg: sold 50% at 8.962e-05 for $143.89 (P&L $+21.85); total trade P&L $+22.38. stop gap: market 7.634e-05 was 1.1% below the stop 7.722e-05; filled +9.2% vs planned -10%; re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #38 closed 5650 min earlier (win)

## Lesson
What worked: entry score 14.64, liq $48,817; 5m +217% / 1h +375%; vol1h/liq 0.85; 1h buys/sells 134/56; held 12m 18s; stop gap: market 7.634e-05 was 1.1% below the stop 7.722e-05; filled +9.2% vs planned -10%; re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #38 closed 5650 min earlier (win). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x21464abefb20b62a36cdc2420d894887f03ba848874edfd8b284d5ab4f3e2792
