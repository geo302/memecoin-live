---
trade: 116
run: 2
symbol: "LeafMind"
name: "LeafMind"
contract: "0x474c4576b7fE2633a339a8ED88D87E02bebE3986"
pair: "0x33ff6b491b9b14b5fed698d3249302746abb1f73764f51c023987e234dce2697"
result: "win"
pnl_usd: 123.435134
pnl_pct: 60.036544
exit_type: "TP"
exit_reason: "Take-profit hit (runner hard TP: price 1.655e-04 >= target 1.646e-04 = +100%) | TP1 leg: sold 50% at 9.956e-05 for $123.71 (P&L $+20.91); total trade P&L $+123.44"
entry_time: "2026-12-25T12:35:13-05:00"
exit_time: "2026-12-25T12:40:54.544090-05:00"
entry_price: 8.2e-05
exit_price: 0.000164
usd_in: 205.6
hold_time: "5m 41s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 41121.26
peak_price: 0.000165
max_drawdown_pct: -3.576061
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
smart_wallet_count: 33
smart_wallets: ["0x15898bd22d13f20c2301bb0ac3800610990e7a6e", "0x9b75363cf96e890261ca188417429feff0bf671d", "0xb8b291c6c9689636d290721aeea38f0358f68b41", "0xbb8835c58e3fb1c2b5da1dbc7dd00328b62417ef", "0xe7e7d41e486c0efcaa41b5dd559f2dab16a2c646", "0x56c7b49a3f8e7a5112fb2b0c47bc20d3ced8757e", "0x5fc972a755814d8750da6f82a87b728e686e80fe", "0x775119c350927105fe34adfca21bdb4fc79a6f8f", "0xc7fbdc621ea5a8f388bd8de3603898bfec18a134", "0xfac66ff923357377344dddbacbff3ca4df70cfb4", "0x2e4d8bf1c91795277701d5dd5f0b94498ef16bf2", "0x70d4d3b9d816c76da4b556531534f7524d13978a", "0xde61a42e97eb2adc50c3ddfc3b28f6792200b6ae", "0xe5c6232258fa1e3af3bf4a213cabc788069ce345", "0xfd9a17045bde98ed7730679cf0ee158f94ceb4a7", "0x00307064ed27da59791a1a63ff3f3515bf4d84bd", "0x2cdb2119a0aebdbc23b07f5d056d61ebd16c1d4a", "0x07189de5fd79056213b7b4450c1aa195062b7181", "0x268d76fde8c7dad711eec73f1304e0be3dd88ba0", "0x1d6c55af559629b8588dbd2e450fc73041a7de23", "0x488cbc94885ee59da247100f9b55d415274de7a5", "0xc98210e28ef07b3b48e2cd5f670e8198b4dccee7", "0x94d987b89e9a6164be57ed65771dcf91754ebd2a", "0xde997233bbd685be8907479c1081733ca1c0f25c", "0xf365a74cad47fd0fa1c9a783c1d15b9274d29792", "0x84da31bac82feb5dc850584c0a5708e242f9e1fa", "0xd3dfb4913a793ad43e0092ff8a68e054f79a44f0", "0xe18da88cb5e000750c11050b24cd4a700a2ae072", "0xa2b944cd37af0984b7e950fe023785e4879517e5", "0x2292e4787c29775fc2622bed96ebbc553a7f37f8", "0x05e74bdcf2928bb7eddb616acc70ba03fd4b42ad", "0x063ac9dacbd8e12978d85e0b4cecaa6cd0a9cf53", "0xb504061ced235f02596fd5bff1e2075ca09772e3"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/tp"]
---
# R2-T116 LeafMind

Coin: [[LeafMind-474c3986]]  ·  Exit: [[Exit TP]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +60.04% ($+123.4351)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +59.68% (need +50..+300), 1h +1324% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.51 (need >=0.82)
- [[Rule F3]] **PASS**: liq $41,121 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 108/34=3.18 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 8.949e-05->8.96e-05 (+0.1%, need -5%..+10%), liq $41,121->$41,149 (+0.1%, need >=-5%), 5m +59.86% (need +50..+300), buys/sells 109/34=3.21 (need >=2)
- [[Rule b]] **PASS**: score 16.86 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 33 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1324% 5m +59.68%, 1h buys/sells 108/34, vol1h/liq 1.51, score 16.86; smart wallets 33 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $205.60 (1% of $41,121 liq = $411.21, cap 5% eq $529.35, 95% cash $10,057.72; binding: 1% liq; x0.5 young pool <1h (age 7m) from $411.21); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +59.68% (need +50..+300), 1h +1324% (need <= +3500); F2 PASS vol1h/liq 1.51 (need >=0.82); F3 PASS liq $41,121 (need >=$20k); F4 PASS buys/sells 108/34=3.18 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 8.949e-05->8.96e-05 (+0.1%, need -5%..+10%), liq $41,121->$41,149 (+0.1%, need >=-5%), 5m +59.86% (need +50..+300), buys/sells 109/34=3.21 (need >=2)

## Exit
Take-profit hit (runner hard TP: price 1.655e-04 >= target 1.646e-04 = +100%) | TP1 leg: sold 50% at 9.956e-05 for $123.71 (P&L $+20.91); total trade P&L $+123.44

## Mistake
None (win +60.0%, $+123.44): Take-profit hit (runner hard TP: price 1.655e-04 >= target 1.646e-04 = +100%) | TP1 leg: sold 50% at 9.956e-05 for $123.71 (P&L $+20.91); total trade P&L $+123.44. TP filled at market +101.0% vs +25% target (price jumped between checks)

## Lesson
What worked: entry score 16.86, liq $41,121; 5m +59.68% / 1h +1324%; vol1h/liq 1.51; 1h buys/sells 108/34; held 5m 41s; TP filled at market +101.0% vs +25% target (price jumped between checks). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x33ff6b491b9b14b5fed698d3249302746abb1f73764f51c023987e234dce2697
