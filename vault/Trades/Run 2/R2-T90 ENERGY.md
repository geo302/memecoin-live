---
trade: 90
run: 2
symbol: "ENERGY"
name: "Energy coin"
contract: "0xEE667bC7BDC80Ec59280e98A8302e635E7F6d5cc"
pair: "0xe8b791321c06ac124efce8b3480186b683a131a9fa827a57f7fde5d44597546d"
result: "win"
pnl_usd: 92.939024
pnl_pct: 59.431528
exit_type: "TP"
exit_reason: "Take-profit hit (runner hard TP: price 1.062e-04 >= target 1.054e-04 = +100%) | TP1 leg: sold 50% at 6.270e-05 for $92.63 (P&L $+14.44); total trade P&L $+92.94"
entry_time: "2026-12-20T18:35:50-05:00"
exit_time: "2026-12-20T18:43:04.436441-05:00"
entry_price: 5.3e-05
exit_price: 0.000106
usd_in: 156.38
hold_time: "7m 14s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 31276.66
peak_price: 0.000106
max_drawdown_pct: -6.371959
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
smart_wallet_count: 31
smart_wallets: ["0x81d6c0dd01d150036b73c3e89614c90245ddeb15", "0x86b7e81ddb269e071d0b39b9c9863f1ec4acb85f", "0xc1490a3b00afe4eb93ac56bc423a83e020528b0d", "0x67ea91879d3c0e27709b921ef09e8981dc72bd00", "0xa4789cb2ca231f757e013a70e56aeffedc957b84", "0xcab25f19cc2edf4c29a2c90c5ec2b25ca72ba024", "0x7f792f29e1a4dec26308d663ae70910139f726f1", "0x434efde35cd7e308d6e9b16e80eea16c4f66e75d", "0x7e1116b7d66058c92677571bf73b5266dd9298ad", "0x81ac570abb9d1a6ca87bcd91851094b0b42769e9", "0x15f9a90824fdfffbd224bb25ec3f727f316093e7", "0x088dc2f95456817b05635412c7f2573502f2e5e6", "0x4f3ba52a8a55483d4d4b32973a0b9164a6fb48c0", "0x6309729db781c9d75058929f1c67419e220b3773", "0x5c48975b59a0defb327e217ea9d735ba74e50802", "0x2f161bebb2b49278be30591ab53fe86844a978e0", "0x4146c53aafd3f3dd604213cff60c93959b571222", "0xee6bd4a10698cdb52bbd4033f9fbbb89cdba240c", "0x512d8d1a4f865ce59570d1a26ba7d1c073e48302", "0x33a243d0e14bbe59d16ed3555754cc418c62dc1e", "0x07c83391b498f4a308a37fa49c14df45ade23d6b", "0x2551a3055feef87d1582839a65b06f31ddfaf13e", "0x6a7287e8d83f527be977a8fdb0889214bd178b4a", "0x395ed35e19ed63555843c75fa155d12672fe55fc", "0x5fac5d9f8138b0ca1eaa485947dee40d3960f613", "0x27ec4e1392409c5d2643c8e2ec59ade2b3dcf655", "0x63d7ae2a843e871c75aab34e3e5b281170db9f96", "0xeddc48481a2f84b052e1c8f976f0a193cf990c3f", "0x3b7afe6616573c50f3a0fda5e8d9dba8b7b88b6a", "0xc651ced76fdcb8a2def3a38e89e24ac759969a1e", "0x8982528dbe21c37fc257cbe60ebb77ffd4ca8a1a"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/tp"]
---
# R2-T90 ENERGY

Coin: [[ENERGY-ee66d5cc]]  ·  Exit: [[Exit TP]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +59.43% ($+92.9390)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +68.74% (need +50..+300), 1h +543% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] **PASS**: liq $31,277 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 77/34=2.26 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.938e-05->5.212e-05 (+5.5%, need -5%..+10%), liq $31,277->$32,345 (+3.4%, need >=-5%), 5m +78.13% (need +50..+300), buys/sells 79/35=2.26 (need >=2)
- [[Rule b]] **PASS**: score 14.48 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 31 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +543% 5m +68.74%, 1h buys/sells 77/34, vol1h/liq 0.95, score 14.48; smart wallets 31 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $156.38 (1% of $31,277 liq = $312.77, cap 5% eq $528.81, 95% cash $10,047.33; binding: 1% liq; x0.5 young pool <1h (age 12m) from $312.77); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +68.74% (need +50..+300), 1h +543% (need <= +3500); F2 PASS vol1h/liq 0.95 (need >=0.82); F3 PASS liq $31,277 (need >=$20k); F4 PASS buys/sells 77/34=2.26 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.938e-05->5.212e-05 (+5.5%, need -5%..+10%), liq $31,277->$32,345 (+3.4%, need >=-5%), 5m +78.13% (need +50..+300), buys/sells 79/35=2.26 (need >=2)

## Exit
Take-profit hit (runner hard TP: price 1.062e-04 >= target 1.054e-04 = +100%) | TP1 leg: sold 50% at 6.270e-05 for $92.63 (P&L $+14.44); total trade P&L $+92.94

## Mistake
None (win +59.4%, $+92.94): Take-profit hit (runner hard TP: price 1.062e-04 >= target 1.054e-04 = +100%) | TP1 leg: sold 50% at 6.270e-05 for $92.63 (P&L $+14.44); total trade P&L $+92.94. TP filled at market +101.5% vs +25% target (price jumped between checks); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #72 closed 8233 min earlier (win)

## Lesson
What worked: entry score 14.48, liq $31,277; 5m +68.74% / 1h +543%; vol1h/liq 0.95; 1h buys/sells 77/34; held 7m 14s; TP filled at market +101.5% vs +25% target (price jumped between checks); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #72 closed 8233 min earlier (win). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xe8b791321c06ac124efce8b3480186b683a131a9fa827a57f7fde5d44597546d
