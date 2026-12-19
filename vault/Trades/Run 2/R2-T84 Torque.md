---
trade: 84
run: 2
symbol: "Torque"
name: "Torque Trade"
contract: "0xb200000000000000000000d760810b6e858AFfA1"
pair: "0x3373b152db8e36e001b6dd6a5a2a05c6add29eee54898b2de0c463b44d38b7a4"
result: "loss"
pnl_usd: -19.357511
pnl_pct: -13.902263
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 4.113e-05 <= stop 4.200e-05)"
entry_time: "2026-12-18T19:14:37-05:00"
exit_time: "2026-12-18T19:14:42.064702-05:00"
entry_price: 4.5e-05
exit_price: 3.9e-05
usd_in: 139.24
hold_time: "0m 05s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 27847.61
peak_price: 4.5e-05
max_drawdown_pct: -8.922315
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
smart_wallet_count: 15
smart_wallets: ["0x329ca263df30c3e506c39081403ec95d5942ece8", "0x3e2d406946312425d928c7d14be15ca561fcb025", "0x67337a62e42f0e021323d4feeec22ddf431aa8ae", "0xd9bc5189fa908e9626ff0713d6a979a639566f48", "0x73cdbf77daad749bdfcd3eab8a50d7fd9bd9bb73", "0x8731836e5e293204f0a046e869f1a8010a341a1a", "0xafa54e6945803ec0025bb5adf7dea1e50c32bb41", "0x01fe004d770b24ebfe771e37090addf75183b065", "0x11e93069d9046cdb9b963eb555cfba6b1f5b62cb", "0x8e04c39d356aecd647dc72b709b1174a6fb02eef", "0xb2d8c700b05437547c2eeef189e117fdf0f4442d", "0xce628e9ed04981ce3edc40b9182b23c621ace777", "0xbb9e3400f847746bd27796f36e25e4bb37ba5366", "0x4f7aac78a8aad10b300660b82cf0bacc40dc4a0a", "0x035239dd57a4716e14e4a00f84b8fa7ee03e152e"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T84 Torque

Coin: [[Torque-b200ffa1]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -13.90% ($-19.3575)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +100% (need +50..+300), 1h +435% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] **PASS**: liq $27,848 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 302/117=2.58 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.139e-05->4.252e-05 (+2.7%, need -5%..+10%), liq $27,848->$28,326 (+1.7%, need >=-5%), 5m +94.85% (need +50..+300), buys/sells 319/119=2.68 (need >=2)
- [[Rule b]] **PASS**: score 15.05 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 15 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +435% 5m +100%, 1h buys/sells 302/117, vol1h/liq 0.88, score 15.05; smart wallets 15 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $139.24 (1% of $27,848 liq = $278.48, cap 5% eq $532.34, 95% cash $10,114.45; binding: 1% liq; x0.5 young pool <1h (age 9m) from $278.48); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +100% (need +50..+300), 1h +435% (need <= +3500); F2 PASS vol1h/liq 0.88 (need >=0.82); F3 PASS liq $27,848 (need >=$20k); F4 PASS buys/sells 302/117=2.58 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.139e-05->4.252e-05 (+2.7%, need -5%..+10%), liq $27,848->$28,326 (+1.7%, need >=-5%), 5m +94.85% (need +50..+300), buys/sells 319/119=2.68 (need >=2)

## Exit
Stop-loss hit (price 4.113e-05 <= stop 4.200e-05)

## Mistake
Loss -13.9% ($-19.36): Stop-loss hit (price 4.113e-05 <= stop 4.200e-05). stop gap: market 4.113e-05 was 2.1% below the stop 4.2e-05; filled -13.9% vs planned -10%. Entry facts: entry score 15.05, liq $27,848; 5m +100% / 1h +435%; vol1h/liq 0.88; 1h buys/sells 302/117; held 0m 05s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x3373b152db8e36e001b6dd6a5a2a05c6add29eee54898b2de0c463b44d38b7a4
