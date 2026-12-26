---
trade: 77
run: 2
symbol: "CLANK"
name: "CLANK INU"
contract: "0x9B2Aa19839c38C442EDA11E58B31088F6F2fb5A9"
pair: "0x28c5f02f4c8d866d7314172e795930cfbdc5c79d634258f8a1d5aadea52821dd"
result: "win"
pnl_usd: 37.163536
pnl_pct: 29.341178
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 7.819e-05; price 6.510e-05) | TP1 leg: sold 50% at 5.942e-05 for $78.19 (P&L $+14.86); total trade P&L $+37.16"
entry_time: "2026-12-16T09:06:08-05:00"
exit_time: "2026-12-16T09:11:12.832636-05:00"
entry_price: 4.8e-05
exit_price: 6.5e-05
usd_in: 126.66
hold_time: "5m 04s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 25330.64
peak_price: 7.8e-05
max_drawdown_pct: -16.741955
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
smart_wallet_count: 23
smart_wallets: ["0x81d6c0dd01d150036b73c3e89614c90245ddeb15", "0xb6e0aa196f0bb8b2114d95e9552f91f2e3d4560d", "0x311f4c96fe61fe6e84d9f43e64739b66588e2b64", "0x86b7e81ddb269e071d0b39b9c9863f1ec4acb85f", "0xc1490a3b00afe4eb93ac56bc423a83e020528b0d", "0x67ea91879d3c0e27709b921ef09e8981dc72bd00", "0xa4789cb2ca231f757e013a70e56aeffedc957b84", "0xcab25f19cc2edf4c29a2c90c5ec2b25ca72ba024", "0x7f792f29e1a4dec26308d663ae70910139f726f1", "0x434efde35cd7e308d6e9b16e80eea16c4f66e75d", "0x7e1116b7d66058c92677571bf73b5266dd9298ad", "0x15f9a90824fdfffbd224bb25ec3f727f316093e7", "0x088dc2f95456817b05635412c7f2573502f2e5e6", "0x4f3ba52a8a55483d4d4b32973a0b9164a6fb48c0", "0x6309729db781c9d75058929f1c67419e220b3773", "0x2f161bebb2b49278be30591ab53fe86844a978e0", "0xf07e1d831dc81ba89fd28737228745e38721d2dd", "0x4146c53aafd3f3dd604213cff60c93959b571222", "0xee6bd4a10698cdb52bbd4033f9fbbb89cdba240c", "0x512d8d1a4f865ce59570d1a26ba7d1c073e48302", "0x07c83391b498f4a308a37fa49c14df45ade23d6b", "0x2551a3055feef87d1582839a65b06f31ddfaf13e", "0xeea45cef37e3fa4c10cfcc44ac49853e6dd8c235"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T77 CLANK

Coin: [[CLANK-9b2ab5a9]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +29.34% ($+37.1635)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +141% (need +50..+300), 1h +690% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.30 (need >=0.82)
- [[Rule F3]] **PASS**: liq $25,331 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 83/36=2.31 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.328e-05->4.56e-05 (+5.4%, need -5%..+10%), liq $25,331->$26,130 (+3.2%, need >=-5%), 5m +154% (need +50..+300), buys/sells 85/37=2.30 (need >=2)
- [[Rule b]] **PASS**: score 14.91 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 23 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +690% 5m +141%, 1h buys/sells 83/36, vol1h/liq 1.30, score 14.91; smart wallets 23 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $126.66 (1% of $25,331 liq = $253.31, cap 5% eq $534.57, 95% cash $10,156.77; binding: 1% liq; x0.5 young pool <1h (age 7m) from $253.31); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +141% (need +50..+300), 1h +690% (need <= +3500); F2 PASS vol1h/liq 1.30 (need >=0.82); F3 PASS liq $25,331 (need >=$20k); F4 PASS buys/sells 83/36=2.31 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.328e-05->4.56e-05 (+5.4%, need -5%..+10%), liq $25,331->$26,130 (+3.2%, need >=-5%), 5m +154% (need +50..+300), buys/sells 85/37=2.30 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 7.819e-05; price 6.510e-05) | TP1 leg: sold 50% at 5.942e-05 for $78.19 (P&L $+14.86); total trade P&L $+37.16

## Mistake
None (win +29.3%, $+37.16): Trailing stop hit (runner 15% below peak 7.819e-05; price 6.510e-05) | TP1 leg: sold 50% at 5.942e-05 for $78.19 (P&L $+14.86); total trade P&L $+37.16. trail exit -16.7% from peak 7.819e-05 (peak +63.2% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #74 closed 1289 min earlier (loss)

## Lesson
What worked: entry score 14.91, liq $25,331; 5m +141% / 1h +690%; vol1h/liq 1.3; 1h buys/sells 83/36; held 5m 04s; trail exit -16.7% from peak 7.819e-05 (peak +63.2% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #74 closed 1289 min earlier (loss). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x28c5f02f4c8d866d7314172e795930cfbdc5c79d634258f8a1d5aadea52821dd
