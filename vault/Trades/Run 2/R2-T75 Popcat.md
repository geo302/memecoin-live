---
trade: 75
run: 2
symbol: "Popcat"
name: "Popcat"
contract: "0x964f1691ce13Dd867667986de3CB71472e086C61"
pair: "0xed8d087243faccecb76bed3c31657fb7a9ab5168d5110b71a6b5df42556b632c"
result: "win"
pnl_usd: 45.680394
pnl_pct: 40.706107
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 9.152e-05; price 7.778e-05) | TP1 leg: sold 50% at 6.716e-05 for $73.21 (P&L $+17.10); total trade P&L $+45.68"
entry_time: "2026-12-15T23:26:01-05:00"
exit_time: "2026-12-15T23:27:27.082875-05:00"
entry_price: 5.1e-05
exit_price: 7.7e-05
usd_in: 112.22
hold_time: "1m 26s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 22444.63
peak_price: 9.2e-05
max_drawdown_pct: -15.007902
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
smart_wallet_count: 29
smart_wallets: ["0xf504d52e00cacf997482955971246c67cb8ab2dc", "0x06540a2c50d7db60b5cc1e62431661bbb047c817", "0x592dfe8347151b7c2852b3d2a2adab6ed3132fa2", "0xba6ca46248ccf860bbd60eff9c9c2bd1ecf1e9bb", "0xa4a5fc8f7e7d2560742a8fc6dbce4123c5d2dd30", "0x64d1fca797c1706e1563b4f0f5c0a8c591dada3a", "0x7bac3775b12b54047e6ea0ce8b561fb13986a690", "0x5f2d6d62cc7c075eba67f3511cf9ddf2e7fa71f7", "0x06d7d1f36190db2f98c0adbe0e3cadc986429227", "0x0cbae825ed1673bea739fb66e5f15562fdaba375", "0x6dcf26674ca82776cbe3fd3246d075b987df4a91", "0xec850eaa37b06377742a4bd7aa83b243f71b2e8e", "0x49aebadb01534a5000cfcb5a43010479bfad881a", "0x16c8605bd94cd1e523997ec5516e431052f395f7", "0xcd9801c801dbe5b5b4c5d459ca09008ed88a1788", "0xee90934f860332a66622006452fb9ae211cedd7f", "0xa2f3b0a218e15299f4f3b375a02b2f6397c54def", "0xc0bbb49ee88afc4b1e6b98ab282a059670889d01", "0x8fa608337c21f3cdca7e2182d0cc0554a9eb71df", "0x13ed7685593c9442a7805b1f8b567189bb2c1077", "0x4174618dc4c77b04ec3b31f2d37877a1f43e3a95", "0x2d627b33bc7f3893fec6072f461beda5e32f4161", "0x5cb44f08444ec40fcd7a91392c678cacc429fc5d", "0x93a7f5651dea1aa2c88c40dc19805a0a17f0ff3a", "0x48f630be9db3e5cf7f2a5eeece2ac6df4a3987f2", "0x941f19c675ecb668500991a5fbfb3d679d2949a4", "0x26c0b85084d7a77ae0fb5211bfc0636e16e04281", "0x91044ab7fa67a18f732b91818c30eb9f7d161f54", "0x7ce24eb809145554a4cc84ce1a2dbd1b731a67ab"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T75 Popcat

Coin: [[Popcat-964f6c61]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +40.71% ($+45.6804)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +227% (need +50..+300), 1h +896% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.45 (need >=0.82)
- [[Rule F3]] **PASS**: liq $22,445 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 88/39=2.26 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.207e-05->4.618e-05 (+9.8%, need -5%..+10%), liq $22,445->$23,730 (+5.7%, need >=-5%), 5m +259% (need +50..+300), buys/sells 91/40=2.27 (need >=2)
- [[Rule b]] **PASS**: score 14.96 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 29 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +896% 5m +227%, 1h buys/sells 88/39, vol1h/liq 1.45, score 14.96; smart wallets 29 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $112.22 (1% of $22,445 liq = $224.45, cap 5% eq $529.73, 95% cash $10,064.88; binding: 1% liq; x0.5 young pool <1h (age 6m) from $224.45); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +227% (need +50..+300), 1h +896% (need <= +3500); F2 PASS vol1h/liq 1.45 (need >=0.82); F3 PASS liq $22,445 (need >=$20k); F4 PASS buys/sells 88/39=2.26 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.207e-05->4.618e-05 (+9.8%, need -5%..+10%), liq $22,445->$23,730 (+5.7%, need >=-5%), 5m +259% (need +50..+300), buys/sells 91/40=2.27 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 9.152e-05; price 7.778e-05) | TP1 leg: sold 50% at 6.716e-05 for $73.21 (P&L $+17.10); total trade P&L $+45.68

## Mistake
None (win +40.7%, $+45.68): Trailing stop hit (runner 15% below peak 9.152e-05; price 7.778e-05) | TP1 leg: sold 50% at 6.716e-05 for $73.21 (P&L $+17.10); total trade P&L $+45.68. trail exit -15.0% from peak 9.152e-05 (peak +78.5% vs entry)

## Lesson
What worked: entry score 14.96, liq $22,445; 5m +227% / 1h +896%; vol1h/liq 1.45; 1h buys/sells 88/39; held 1m 26s; trail exit -15.0% from peak 9.152e-05 (peak +78.5% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xed8d087243faccecb76bed3c31657fb7a9ab5168d5110b71a6b5df42556b632c
