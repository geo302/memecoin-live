---
trade: 60
run: 2
symbol: "ABR"
name: "American Bitcoin Reserve"
contract: "0x3E132Bb4A938e83549fFBa66B9FA79fE46d88308"
pair: "0x4f7a1c5ea973f352b75c24a27d72d7eb9d880fa02955e24cf5e6619f0fd4013e"
result: "loss"
pnl_usd: -13.378867
pnl_pct: -11.839705
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 4.243e-05 <= stop 4.443e-05)"
entry_time: "2026-12-12T15:19:40-05:00"
exit_time: "2026-12-12T15:20:24.789841-05:00"
entry_price: 4.8e-05
exit_price: 4.2e-05
usd_in: 113.0
hold_time: "0m 44s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 22601.0
peak_price: 5.1e-05
max_drawdown_pct: -16.642802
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
smart_wallet_count: 37
smart_wallets: ["0xf504d52e00cacf997482955971246c67cb8ab2dc", "0xd202aa1c878e5e4b722831c5892655fe20514205", "0x592dfe8347151b7c2852b3d2a2adab6ed3132fa2", "0xba6ca46248ccf860bbd60eff9c9c2bd1ecf1e9bb", "0xa4a5fc8f7e7d2560742a8fc6dbce4123c5d2dd30", "0x64d1fca797c1706e1563b4f0f5c0a8c591dada3a", "0x7bac3775b12b54047e6ea0ce8b561fb13986a690", "0x5f2d6d62cc7c075eba67f3511cf9ddf2e7fa71f7", "0x06d7d1f36190db2f98c0adbe0e3cadc986429227", "0x0cbae825ed1673bea739fb66e5f15562fdaba375", "0x6dcf26674ca82776cbe3fd3246d075b987df4a91", "0x02a4823a6b4a7d59dea5858db2ae1a4fccb7a20c", "0x15cbe6e3089ed70f6ed1454709acdd2e60d45e01", "0x1ddcfd648a7b96389b3a67fffb49d1f63ce25cc2", "0x283041e70b59f175d2afa5751f69f8e924a6d34c", "0x3a12254b6638608389c1bc645211f5e943567285", "0x3e4abf5ea6065fece614f08dd7af541c708e7105", "0x478670490a8ddc2e9e57356bed4b24db47a54c22", "0x5c4be4643ba00fb0c6658a7b3df5d433b58a5eb4", "0x6e018914b9f7218c5c726d09fc2bfdf515cad11f", "0x7827a4623998f55ce581dd12017f7ea9e4e5c463", "0x813cc024a524e624850f5328e5971054bd44536a", "0x8f90fa1b5f581aff10592b9d55e39d4c32f881e6", "0x9323515e6a6db14ef0631c1db8ffd8f1779f6a2c", "0x9f7dbc5de4c155414091d53d2ceb16ff5d43e9a5", "0xa5d1166ab6075d5bce8dd77ea9a2dbeda458266e", "0xb003133b6065c1aa80270a7c3874cffea42e3ad1", "0xb209697537c3e18f259622211a900c931b4e79b4", "0xb7ab79dee34faf1860095e08ff6bb4de82155f9e", "0xc3103189baf1208370a43d3d2b6faa5e398752de", "0xc38b81fc8920eed587465f38ebb26d6b6d518c73", "0x16c8605bd94cd1e523997ec5516e431052f395f7", "0xcd9801c801dbe5b5b4c5d459ca09008ed88a1788", "0xee90934f860332a66622006452fb9ae211cedd7f", "0x7ae6fe4af15b68ba8d851066d176af5fdbca4180", "0xa2f3b0a218e15299f4f3b375a02b2f6397c54def", "0x22a536d6fd20c58e17f47af3163b1560530a996c"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T60 ABR

Coin: [[ABR-3e138308]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -11.84% ($-13.3789)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +95.96% (need +50..+300), 1h +844% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] **PASS**: liq $22,601 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 75/24=3.12 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 4.144e-05->4.51e-05 (+8.8%, need -5%..+10%), liq $22,601->$23,757 (+5.1%, need >=-5%), 5m +113% (need +50..+300), buys/sells 76/25=3.04 (need >=2)
- [[Rule b]] **PASS**: score 16.17 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 37 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +844% 5m +95.96%, 1h buys/sells 75/24, vol1h/liq 0.92, score 16.17; smart wallets 37 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $113.00 (1% of $22,601 liq = $226.01, cap 5% eq $536.19, 95% cash $10,187.61; binding: 1% liq; x0.5 young pool <1h (age 10m) from $226.01); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +95.96% (need +50..+300), 1h +844% (need <= +3500); F2 PASS vol1h/liq 0.92 (need >=0.82); F3 PASS liq $22,601 (need >=$20k); F4 PASS buys/sells 75/24=3.12 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 4.144e-05->4.51e-05 (+8.8%, need -5%..+10%), liq $22,601->$23,757 (+5.1%, need >=-5%), 5m +113% (need +50..+300), buys/sells 76/25=3.04 (need >=2)

## Exit
Stop-loss hit (price 4.243e-05 <= stop 4.443e-05)

## Mistake
Loss -11.8% ($-13.38): Stop-loss hit (price 4.243e-05 <= stop 4.443e-05). stop gap: market 4.243e-05 was 4.5% below the stop 4.443e-05; filled -11.8% vs planned -10%; re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #55 closed 1780 min earlier (loss). Entry facts: entry score 16.17, liq $22,601; 5m +95.96% / 1h +844%; vol1h/liq 0.92; 1h buys/sells 75/24; held 0m 44s.

## Lesson
ticker had been traded before; watch repeated tickers (copycat contracts) for a pattern; stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x4f7a1c5ea973f352b75c24a27d72d7eb9d880fa02955e24cf5e6619f0fd4013e
