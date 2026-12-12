---
trade: 57
run: 2
symbol: "CALYPSO"
name: "Claudeligula"
contract: "0xfc2229dC1B4A98a921Bb406FbB6e6Ee8950c6fa1"
pair: "0xc2adedf70a24b67f52fb96ceabe20f37e065fac319b06783bc85074941f963b7"
result: "win"
pnl_usd: 46.004557
pnl_pct: 27.641986
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.260e-04; price 1.037e-04) | TP1 leg: sold 50% at 9.157e-05 for $99.67 (P&L $+16.46); total trade P&L $+46.00"
entry_time: "2026-12-11T15:53:14-05:00"
exit_time: "2026-12-11T15:56:56.721683-05:00"
entry_price: 7.6e-05
exit_price: 0.000103
usd_in: 166.43
hold_time: "3m 42s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 33285.21
peak_price: 0.000126
max_drawdown_pct: -17.725307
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
smart_wallet_count: 24
smart_wallets: ["0x06540a2c50d7db60b5cc1e62431661bbb047c817", "0x1ddcfd648a7b96389b3a67fffb49d1f63ce25cc2", "0x3e4abf5ea6065fece614f08dd7af541c708e7105", "0x9323515e6a6db14ef0631c1db8ffd8f1779f6a2c", "0xb209697537c3e18f259622211a900c931b4e79b4", "0xb7ab79dee34faf1860095e08ff6bb4de82155f9e", "0xc3103189baf1208370a43d3d2b6faa5e398752de", "0x283041e70b59f175d2afa5751f69f8e924a6d34c", "0x3a12254b6638608389c1bc645211f5e943567285", "0x592dfe8347151b7c2852b3d2a2adab6ed3132fa2", "0x5c4be4643ba00fb0c6658a7b3df5d433b58a5eb4", "0x7827a4623998f55ce581dd12017f7ea9e4e5c463", "0x813cc024a524e624850f5328e5971054bd44536a", "0x8f90fa1b5f581aff10592b9d55e39d4c32f881e6", "0xba6ca46248ccf860bbd60eff9c9c2bd1ecf1e9bb", "0x0cbae825ed1673bea739fb66e5f15562fdaba375", "0x49aebadb01534a5000cfcb5a43010479bfad881a", "0xcd9801c801dbe5b5b4c5d459ca09008ed88a1788", "0xee90934f860332a66622006452fb9ae211cedd7f", "0x7ae6fe4af15b68ba8d851066d176af5fdbca4180", "0xa2f3b0a218e15299f4f3b375a02b2f6397c54def", "0xc0bbb49ee88afc4b1e6b98ab282a059670889d01", "0x06d7d1f36190db2f98c0adbe0e3cadc986429227", "0x51c033f09f570d65de9e1a558099646b5a7e2922"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T57 CALYPSO

Coin: [[CALYPSO-fc226fa1]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +27.64% ($+46.0046)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +117% (need +50..+300), 1h +1049% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.54 (need >=0.82)
- [[Rule F3]] **PASS**: liq $33,285 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 125/50=2.50 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.619e-05->6.795e-05 (+2.7%, need -5%..+10%), liq $33,285->$33,801 (+1.6%, need >=-5%), 5m +123% (need +50..+300), buys/sells 133/56=2.38 (need >=2)
- [[Rule b]] **PASS**: score 15.54 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 24 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1049% 5m +117%, 1h buys/sells 125/50, vol1h/liq 1.54, score 15.54; smart wallets 24 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $166.43 (1% of $33,285 liq = $332.85, cap 5% eq $530.47, 95% cash $10,079.01; binding: 1% liq; x0.5 young pool <1h (age 6m) from $332.85); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +117% (need +50..+300), 1h +1049% (need <= +3500); F2 PASS vol1h/liq 1.54 (need >=0.82); F3 PASS liq $33,285 (need >=$20k); F4 PASS buys/sells 125/50=2.50 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.619e-05->6.795e-05 (+2.7%, need -5%..+10%), liq $33,285->$33,801 (+1.6%, need >=-5%), 5m +123% (need +50..+300), buys/sells 133/56=2.38 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.260e-04; price 1.037e-04) | TP1 leg: sold 50% at 9.157e-05 for $99.67 (P&L $+16.46); total trade P&L $+46.00

## Mistake
None (win +27.6%, $+46.00): Trailing stop hit (runner 15% below peak 1.260e-04; price 1.037e-04) | TP1 leg: sold 50% at 9.157e-05 for $99.67 (P&L $+16.46); total trade P&L $+46.00. trail exit -17.7% from peak 0.000126 (peak +65.6% vs entry)

## Lesson
What worked: entry score 15.54, liq $33,285; 5m +117% / 1h +1049%; vol1h/liq 1.54; 1h buys/sells 125/50; held 3m 42s; trail exit -17.7% from peak 0.000126 (peak +65.6% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xc2adedf70a24b67f52fb96ceabe20f37e065fac319b06783bc85074941f963b7
