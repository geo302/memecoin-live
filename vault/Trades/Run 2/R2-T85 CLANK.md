---
trade: 85
run: 2
symbol: "CLANK"
name: "CLANK INU"
contract: "0x373017015Ac1D98489d2C2910B169533A525F18E"
pair: "0x497a2a63f129993b32b1a78b0e10018be3bc97cfd2b96aac48985cae4a0e6150"
result: "win"
pnl_usd: 36.885588
pnl_pct: 24.432396
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 9.105e-05; price 6.981e-05) | TP1 leg: sold 50% at 6.415e-05 for $89.98 (P&L $+14.49); total trade P&L $+36.89"
entry_time: "2026-12-19T00:49:42-05:00"
exit_time: "2026-12-19T00:57:15.728447-05:00"
entry_price: 5.4e-05
exit_price: 6.9e-05
usd_in: 150.97
hold_time: "7m 33s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 30194.29
peak_price: 9.1e-05
max_drawdown_pct: -23.330073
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
smart_wallet_count: 36
smart_wallets: ["0xd202aa1c878e5e4b722831c5892655fe20514205", "0x592dfe8347151b7c2852b3d2a2adab6ed3132fa2", "0xba6ca46248ccf860bbd60eff9c9c2bd1ecf1e9bb", "0x64d1fca797c1706e1563b4f0f5c0a8c591dada3a", "0x7bac3775b12b54047e6ea0ce8b561fb13986a690", "0x5f2d6d62cc7c075eba67f3511cf9ddf2e7fa71f7", "0x06d7d1f36190db2f98c0adbe0e3cadc986429227", "0x0cbae825ed1673bea739fb66e5f15562fdaba375", "0x6dcf26674ca82776cbe3fd3246d075b987df4a91", "0xec850eaa37b06377742a4bd7aa83b243f71b2e8e", "0x49aebadb01534a5000cfcb5a43010479bfad881a", "0x16c8605bd94cd1e523997ec5516e431052f395f7", "0xcd9801c801dbe5b5b4c5d459ca09008ed88a1788", "0xee90934f860332a66622006452fb9ae211cedd7f", "0x7ae6fe4af15b68ba8d851066d176af5fdbca4180", "0xa2f3b0a218e15299f4f3b375a02b2f6397c54def", "0x22a536d6fd20c58e17f47af3163b1560530a996c", "0xc0bbb49ee88afc4b1e6b98ab282a059670889d01", "0x8fa608337c21f3cdca7e2182d0cc0554a9eb71df", "0xe59bf8b99b410d7c1e23e28c0052c020014f2b6b", "0x13ed7685593c9442a7805b1f8b567189bb2c1077", "0xb7a4c40120bc9cea3ee7eb2dd2ac17fe53468a6f", "0x4ed4d9f7d8da96cfc8051fa8559e5a4e519d6b5c", "0x4174618dc4c77b04ec3b31f2d37877a1f43e3a95", "0x2d627b33bc7f3893fec6072f461beda5e32f4161", "0x3316a43ebea279139a7cc96adcff4f374d499935", "0x5cb44f08444ec40fcd7a91392c678cacc429fc5d", "0x93a7f5651dea1aa2c88c40dc19805a0a17f0ff3a", "0x941f19c675ecb668500991a5fbfb3d679d2949a4", "0x26c0b85084d7a77ae0fb5211bfc0636e16e04281", "0xa4a5fc8f7e7d2560742a8fc6dbce4123c5d2dd30", "0x7ce24eb809145554a4cc84ce1a2dbd1b731a67ab", "0x0f6226b873a5adb272b3afd4a86665e188f5bc0b", "0xf504d52e00cacf997482955971246c67cb8ab2dc", "0xfbe21b6e37cbe46ad25a0dd008c94cffb22fbcb9", "0xffaeecae09fc83dee2fc50cd0878ce83d233ae9c"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T85 CLANK

Coin: [[CLANK-3730f18e]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +24.43% ($+36.8856)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +198% (need +50..+300), 1h +750% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] **PASS**: liq $30,194 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 82/36=2.28 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.3e-05->5.299e-05 (-0.0%, need -5%..+10%), liq $30,194->$30,185 (-0.0%, need >=-5%), 5m +119% (need +50..+300), buys/sells 83/36=2.31 (need >=2)
- [[Rule b]] **PASS**: score 14.78 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 36 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +750% 5m +198%, 1h buys/sells 82/36, vol1h/liq 1.23, score 14.78; smart wallets 36 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $150.97 (1% of $30,194 liq = $301.94, cap 5% eq $531.37, 95% cash $10,096.06; binding: 1% liq; x0.5 young pool <1h (age 6m) from $301.94); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +198% (need +50..+300), 1h +750% (need <= +3500); F2 PASS vol1h/liq 1.23 (need >=0.82); F3 PASS liq $30,194 (need >=$20k); F4 PASS buys/sells 82/36=2.28 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.3e-05->5.299e-05 (-0.0%, need -5%..+10%), liq $30,194->$30,185 (-0.0%, need >=-5%), 5m +119% (need +50..+300), buys/sells 83/36=2.31 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 9.105e-05; price 6.981e-05) | TP1 leg: sold 50% at 6.415e-05 for $89.98 (P&L $+14.49); total trade P&L $+36.89

## Mistake
None (win +24.4%, $+36.89): Trailing stop hit (runner 15% below peak 9.105e-05; price 6.981e-05) | TP1 leg: sold 50% at 6.415e-05 for $89.98 (P&L $+14.49); total trade P&L $+36.89. trail exit -23.3% from peak 9.105e-05 (peak +69.9% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #83 closed 919 min earlier (loss)

## Lesson
What worked: entry score 14.78, liq $30,194; 5m +198% / 1h +750%; vol1h/liq 1.23; 1h buys/sells 82/36; held 7m 33s; trail exit -23.3% from peak 9.105e-05 (peak +69.9% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #83 closed 919 min earlier (loss). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x497a2a63f129993b32b1a78b0e10018be3bc97cfd2b96aac48985cae4a0e6150
