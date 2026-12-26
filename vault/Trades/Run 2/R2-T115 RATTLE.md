---
trade: 115
run: 2
symbol: "RATTLE"
name: "OpenRattle"
contract: "0xB200000000000000000000a39A9E20D856bEC7d1"
pair: "0x986d066a3f5ee6404ff74504f565d59792beb5a945a7a85389ef15b7152a84b0"
result: "loss"
pnl_usd: -39.513761
pnl_pct: -41.053259
exit_type: "OTHER"
exit_reason: "Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-25 11:14:19 ET (LP provider 0x835dcf05d508dbc15b69fd87fc109bcd3daf8010); no verified sell quote after the pull; active liquidity 0 -> remaining 961,760 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 5.911e-05 for $56.74 (P&L $+8.61); total trade P&L $-39.51"
entry_time: "2026-12-25T11:09:28-05:00"
exit_time: "2026-12-25T11:14:19-05:00"
entry_price: 5e-05
exit_price: 0.0
usd_in: 96.25
hold_time: "0h 04m 51s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 38497.41
peak_price: 5.9e-05
max_drawdown_pct: -7.182502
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
smart_wallet_count: 28
smart_wallets: ["0x61bf446d7647a8bd55d6c63afe5fcf334fba29da", "0x15e8fd4368db493cc35d170807be817e13f7c2c9", "0x01acdc055e39962f26f6f362ac78ca979e99d555", "0x947c7b34216985434c98a77264a18dcef17e63e6", "0x0e9ba2337a867b71f76ae9eca5586f5bcedba52d", "0x5960986f1e2e683e3c3badf49264261930b58985", "0x74b60a430f152a6a5a566396abdb9d45c64fcc34", "0x896137f2d1a08650f32920f8b6cebb9351ad8bc9", "0xa5bb302214d1af70776031e12319dac00cc068c3", "0xbce565f68522b2dd0e9e303103aa882253449aa8", "0xa630f85ff21fa0903072e476ba789e6a482688ee", "0x37629c7cd7b6665af15e7fb039bb873858a57d8a", "0xe142c48a8d0abf545727713aeabd6de25428f2a1", "0x0b2140168affffd67b284421318192de5580bae2", "0xa1fa3fe5652084354658da320bab57f187eb2042", "0x52a7fd3e7bad2d7081ba3f3d8bd84e49863b6a9a", "0x5ad6b9d73c414b03c809cafd3ca0f18a52ee1813", "0x418c00983a4873e18911bfadb5f321875d0fdb83", "0x3067b864284298e7d0fa3cb8c4f8dd854b947bf8", "0x4e78879600189f57f5d5966289b750b4e8b34144", "0xc9e002c7df9f1040708cefd18b58856efbfe5e25", "0x5510242b6a1107bcd9d0403a6f81f7133520e576", "0x59b9981a8c4d2d3838ae693892c7d383ae3a7b13", "0x0e789493126274360bc102c08c718ec177f28b19", "0xceeeab0244861720f6e220e5ee61466c63ca6cc2", "0x47bfbf1d82532487b5b4cfcfa26583e50c0f241a", "0xf49f631593db2ded7cb3b509f6fc510aa45710fc", "0xc965b0d70daf84bf3419236cc394de67aa65037b"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/other"]
---
# R2-T115 RATTLE

Coin: [[RATTLE-b200c7d1]]  ·  Exit: [[Exit OTHER]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -41.05% ($-39.5138)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +64.95% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] **PASS**: liq $38,497 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 65/32=2.03 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.674e-05->5.14e-05 (+10.0%, need -5%..+10%), liq $38,497->$41,134 (+6.9%, need >=-5%), 5m +81.39% (need +50..+300), buys/sells 69/34=2.03 (need >=2)
- [[Rule b]] **PASS**: score 13.98 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 28 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +197% 5m +64.95%, 1h buys/sells 65/32, vol1h/liq 0.92, score 13.98; smart wallets 28 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $192.49 (1% of $38,497 liq = $384.97, cap 5% eq $531.33, 95% cash $10,095.26; binding: 1% liq; x0.5 young pool <1h (age 9m) from $384.97); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +64.95% (need +50..+300), 1h +197% (need <= +3500); F2 PASS vol1h/liq 0.92 (need >=0.82); F3 PASS liq $38,497 (need >=$20k); F4 PASS buys/sells 65/32=2.03 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.674e-05->5.14e-05 (+10.0%, need -5%..+10%), liq $38,497->$41,134 (+6.9%, need >=-5%), 5m +81.39% (need +50..+300), buys/sells 69/34=2.03 (need >=2)

## Exit
Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-25 11:14:19 ET (LP provider 0x835dcf05d508dbc15b69fd87fc109bcd3daf8010); no verified sell quote after the pull; active liquidity 0 -> remaining 961,760 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 5.911e-05 for $56.74 (P&L $+8.61); total trade P&L $-39.51

## Mistake
Loss -41.1% ($-39.51): Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-25 11:14:19 ET (LP provider 0x835dcf05d508dbc15b69fd87fc109bcd3daf8010); no verified sell quote after the pull; active liquidity 0 -> remaining 961,760 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 5.911e-05 for $56.74 (P&L $+8.61); total trade P&L $-39.51. re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #105 closed 3978 min earlier (loss); gave back a +18.7% peak and closed at a loss. Entry facts: entry score 13.98, liq $38,497; 5m +64.95% / 1h +197%; vol1h/liq 0.92; 1h buys/sells 65/32; held 0h 04m 51s.

## Lesson
ticker had been traded before; watch repeated tickers (copycat contracts) for a pattern; trail armed at +15% with an 8% width still lost money; consider a breakeven stop once +15% is reached.

Lesson topics: [[Lesson - Re-entry and copycat tickers]], [[Lesson - Rugs and liquidity pulls]], [[Lesson - Trailing stops]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x986d066a3f5ee6404ff74504f565d59792beb5a945a7a85389ef15b7152a84b0
