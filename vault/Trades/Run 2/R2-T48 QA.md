---
trade: 48
run: 2
symbol: "QA"
name: "Quantum Ant"
contract: "0x0afD93791f11c3caAf3ec36C490F6CB639dB4d85"
pair: "0xe1835b7625986e2af25f49c50bdfda76218172ac4f04b00b8289e6f2b0357c4d"
result: "win"
pnl_usd: 84.174551
pnl_pct: 60.301276
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.220e-04; price 1.019e-04) | TP1 leg: sold 50% at 1.025e-04 for $112.24 (P&L $+42.44); total trade P&L $+84.17"
entry_time: "2026-12-10T13:15:14-05:00"
exit_time: "2026-12-10T13:17:48.326317-05:00"
entry_price: 6.3e-05
exit_price: 0.000101
usd_in: 139.59
hold_time: "2m 34s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 27918.64
peak_price: 0.000122
max_drawdown_pct: -16.474354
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
smart_wallets: ["0x06540a2c50d7db60b5cc1e62431661bbb047c817", "0x9323515e6a6db14ef0631c1db8ffd8f1779f6a2c", "0x9f7dbc5de4c155414091d53d2ceb16ff5d43e9a5", "0xb003133b6065c1aa80270a7c3874cffea42e3ad1", "0xc3103189baf1208370a43d3d2b6faa5e398752de", "0x0a9e06daa1e3c35405f526a2af2fda60971f0a64", "0x4d2554659fa2ef60e084e7f0c0d6bc00fab01bb6", "0x7ede547ecc261530d2544f4d0f11e553e4761f38", "0x8d054c62f000c5e72d685640e565d1438a305900", "0xc12361a69b96a6e4032f00c0f040d528538f940f", "0xd202aa1c878e5e4b722831c5892655fe20514205", "0x28af7737ff7fc80cf7a4dd76504f48dbae3feecb", "0x49ca2a10fd75a94dfce0a66f535e7046dafc882d", "0x71a422fc56e9c3035632181795a7123b2f4afea0", "0x7c70670cf6b7d43bc8b50a9928f25d860d42d14d", "0x80e8c299c36ce8b78496d0a1479d2c6c589d8d61", "0x592dfe8347151b7c2852b3d2a2adab6ed3132fa2", "0xba6ca46248ccf860bbd60eff9c9c2bd1ecf1e9bb", "0xa4a5fc8f7e7d2560742a8fc6dbce4123c5d2dd30", "0x64d1fca797c1706e1563b4f0f5c0a8c591dada3a", "0x5f2d6d62cc7c075eba67f3511cf9ddf2e7fa71f7", "0x06d7d1f36190db2f98c0adbe0e3cadc986429227", "0x0cbae825ed1673bea739fb66e5f15562fdaba375", "0x6dcf26674ca82776cbe3fd3246d075b987df4a91", "0xec850eaa37b06377742a4bd7aa83b243f71b2e8e", "0x49aebadb01534a5000cfcb5a43010479bfad881a", "0x16c8605bd94cd1e523997ec5516e431052f395f7", "0xcd9801c801dbe5b5b4c5d459ca09008ed88a1788", "0xee90934f860332a66622006452fb9ae211cedd7f"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T48 QA

Coin: [[QA-0afd4d85]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +60.30% ($+84.1746)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +57.99% (need +50..+300), 1h +1246% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] **PASS**: liq $27,919 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 62/25=2.48 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 32s [fresh dexscreener pairs, cf MISS, try 2]: price 5.929e-05->5.997e-05 (+1.1%, need -5%..+10%), liq $27,919->$28,101 (+0.7%, need >=-5%), 5m +59.8% (need +50..+300), buys/sells 65/28=2.32 (need >=2)
- [[Rule b]] **PASS**: score 14.89 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 29 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1246% 5m +57.99%, 1h buys/sells 62/25, vol1h/liq 0.93, score 14.89; smart wallets 29 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $139.59 (1% of $27,919 liq = $279.19, cap 5% eq $529.41, 95% cash $10,058.84; binding: 1% liq; x0.5 young pool <1h (age 7m) from $279.19); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +57.99% (need +50..+300), 1h +1246% (need <= +3500); F2 PASS vol1h/liq 0.93 (need >=0.82); F3 PASS liq $27,919 (need >=$20k); F4 PASS buys/sells 62/25=2.48 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 32s [fresh dexscreener pairs, cf MISS, try 2]: price 5.929e-05->5.997e-05 (+1.1%, need -5%..+10%), liq $27,919->$28,101 (+0.7%, need >=-5%), 5m +59.8% (need +50..+300), buys/sells 65/28=2.32 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.220e-04; price 1.019e-04) | TP1 leg: sold 50% at 1.025e-04 for $112.24 (P&L $+42.44); total trade P&L $+84.17

## Mistake
None (win +60.3%, $+84.17): Trailing stop hit (runner 15% below peak 1.220e-04; price 1.019e-04) | TP1 leg: sold 50% at 1.025e-04 for $112.24 (P&L $+42.44); total trade P&L $+84.17. trail exit -16.5% from peak 0.000122 (peak +92.4% vs entry)

## Lesson
What worked: entry score 14.89, liq $27,919; 5m +57.99% / 1h +1246%; vol1h/liq 0.93; 1h buys/sells 62/25; held 2m 34s; trail exit -16.5% from peak 0.000122 (peak +92.4% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xe1835b7625986e2af25f49c50bdfda76218172ac4f04b00b8289e6f2b0357c4d
