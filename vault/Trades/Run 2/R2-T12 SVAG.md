---
trade: 12
run: 2
symbol: "SVAG"
name: "Sovereign Agent"
contract: "0x0682aF70aF8387F79A016907048AD40b30216e8e"
pair: "0x42eaaa22a7ed0aa6895e22035d4d486b39d7f0ff143fca9b1bd5ce218a7ade97"
result: "win"
pnl_usd: 53.043319
pnl_pct: 22.354737
exit_type: "TP"
exit_reason: "Take-profit hit (price 1.189e-04 >= target 1.155e-04)"
entry_time: "2026-11-28T22:05:56-05:00"
exit_time: "2026-11-28T22:11:41.150256-05:00"
entry_price: 9.6e-05
exit_price: 0.000118
usd_in: 237.28
hold_time: "5m 45s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 47455.6
peak_price: 0.000119
max_drawdown_pct: -1.28918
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
smart_wallet_count: 27
smart_wallets: ["0xf504d52e00cacf997482955971246c67cb8ab2dc", "0x06540a2c50d7db60b5cc1e62431661bbb047c817", "0xd202aa1c878e5e4b722831c5892655fe20514205", "0x592dfe8347151b7c2852b3d2a2adab6ed3132fa2", "0xba6ca46248ccf860bbd60eff9c9c2bd1ecf1e9bb", "0xa4a5fc8f7e7d2560742a8fc6dbce4123c5d2dd30", "0x0a9e06daa1e3c35405f526a2af2fda60971f0a64", "0x4d2554659fa2ef60e084e7f0c0d6bc00fab01bb6", "0x64d1fca797c1706e1563b4f0f5c0a8c591dada3a", "0x7ede547ecc261530d2544f4d0f11e553e4761f38", "0x8d054c62f000c5e72d685640e565d1438a305900", "0xc12361a69b96a6e4032f00c0f040d528538f940f", "0x7bac3775b12b54047e6ea0ce8b561fb13986a690", "0x06d7d1f36190db2f98c0adbe0e3cadc986429227", "0x6dcf26674ca82776cbe3fd3246d075b987df4a91", "0xec850eaa37b06377742a4bd7aa83b243f71b2e8e", "0x49aebadb01534a5000cfcb5a43010479bfad881a", "0x16c8605bd94cd1e523997ec5516e431052f395f7", "0xcd9801c801dbe5b5b4c5d459ca09008ed88a1788", "0xee90934f860332a66622006452fb9ae211cedd7f", "0x7ae6fe4af15b68ba8d851066d176af5fdbca4180", "0xa2f3b0a218e15299f4f3b375a02b2f6397c54def", "0xc0bbb49ee88afc4b1e6b98ab282a059670889d01", "0xe59bf8b99b410d7c1e23e28c0052c020014f2b6b", "0x51c033f09f570d65de9e1a558099646b5a7e2922", "0x13ed7685593c9442a7805b1f8b567189bb2c1077", "0xb7a4c40120bc9cea3ee7eb2dd2ac17fe53468a6f"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/tp"]
---
# R2-T12 SVAG

Coin: [[SVAG-06826e8e]]  ·  Exit: [[Exit TP]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +22.35% ($+53.0433)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +125% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] **PASS**: liq $47,456 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 89/36=2.47 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 9.403e-05->9.49e-05 (+0.9%, need -5%..+10%), liq $47,456->$47,683 (+0.5%, need >=-5%), 5m +127% (need +50..+150), buys/sells 90/36=2.50 (need >=2)
- [[Rule b]] **PASS**: score 14.91 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 27 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1043% 5m +125%, 1h buys/sells 89/36, vol1h/liq 0.97, score 14.91; smart wallets 27 (log only); pattern plan SL -10% TP +20% full sell, no trail, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_trial_v1); size $237.28 (1% of $47,456 liq = $474.56, cap 5% eq $521.99, 95% cash $9,917.89; binding: 1% liq; x0.5 young pool <1h (age 6m) from $474.56); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +125% (need +50..+150); F2 PASS vol1h/liq 0.97 (need >=0.82); F3 PASS liq $47,456 (need >=$30k); F4 PASS buys/sells 89/36=2.47 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 9.403e-05->9.49e-05 (+0.9%, need -5%..+10%), liq $47,456->$47,683 (+0.5%, need >=-5%), 5m +127% (need +50..+150), buys/sells 90/36=2.50 (need >=2)

## Exit
Take-profit hit (price 1.189e-04 >= target 1.155e-04)

## Mistake
None (win +22.4%, $+53.04): Take-profit hit (price 1.189e-04 >= target 1.155e-04). TP hit, peak +23.5%; re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #5 closed 6580 min earlier (loss)

## Lesson
What worked: entry score 14.91, liq $47,456; 5m +125% / 1h +1043%; vol1h/liq 0.97; 1h buys/sells 89/36; held 5m 45s; TP hit, peak +23.5%; re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #5 closed 6580 min earlier (loss). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x42eaaa22a7ed0aa6895e22035d4d486b39d7f0ff143fca9b1bd5ce218a7ade97
