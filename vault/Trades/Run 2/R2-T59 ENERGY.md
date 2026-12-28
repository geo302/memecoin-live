---
trade: 59
run: 2
symbol: "ENERGY"
name: "Energy coin"
contract: "0xB2000000000000000000000325187E85d5eCC353"
pair: "0x705a11cb99ee89adcd4be856ed2486bc573e122ebfca10058965a5155492d712"
result: "win"
pnl_usd: 27.619506
pnl_pct: 10.32891
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.457e-04; price 1.208e-04) | TP1 leg: sold 50% at 1.381e-04 for $157.32 (P&L $+23.62); total trade P&L $+27.62"
entry_time: "2026-12-12T02:12:14-05:00"
exit_time: "2026-12-12T02:22:10.228519-05:00"
entry_price: 0.000117
exit_price: 0.00012
usd_in: 267.4
hold_time: "9m 56s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 64545.8
peak_price: 0.000146
max_drawdown_pct: -17.033567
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
smart_wallets: ["0xf504d52e00cacf997482955971246c67cb8ab2dc", "0x06540a2c50d7db60b5cc1e62431661bbb047c817", "0xd202aa1c878e5e4b722831c5892655fe20514205", "0x592dfe8347151b7c2852b3d2a2adab6ed3132fa2", "0xba6ca46248ccf860bbd60eff9c9c2bd1ecf1e9bb", "0x5f2d6d62cc7c075eba67f3511cf9ddf2e7fa71f7", "0x06d7d1f36190db2f98c0adbe0e3cadc986429227", "0x6dcf26674ca82776cbe3fd3246d075b987df4a91", "0xec850eaa37b06377742a4bd7aa83b243f71b2e8e", "0x49aebadb01534a5000cfcb5a43010479bfad881a", "0xee90934f860332a66622006452fb9ae211cedd7f", "0x0a9e06daa1e3c35405f526a2af2fda60971f0a64", "0x4d2554659fa2ef60e084e7f0c0d6bc00fab01bb6", "0x7ede547ecc261530d2544f4d0f11e553e4761f38", "0x8d054c62f000c5e72d685640e565d1438a305900", "0xc12361a69b96a6e4032f00c0f040d528538f940f", "0x1879c8c65138b839b416738311ce298349922f7c", "0x7e308b36c1590b951f956f5df6d391c28c84e822", "0x7ae6fe4af15b68ba8d851066d176af5fdbca4180", "0x49ca2a10fd75a94dfce0a66f535e7046dafc882d", "0x71a422fc56e9c3035632181795a7123b2f4afea0", "0x7c70670cf6b7d43bc8b50a9928f25d860d42d14d", "0x80e8c299c36ce8b78496d0a1479d2c6c589d8d61"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T59 ENERGY

Coin: [[ENERGY-b200c353]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +10.33% ($+27.6195)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +118% (need +50..+300), 1h +633% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] **PASS**: liq $64,546 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 118/50=2.36 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001071->0.0001128 (+5.3%, need -5%..+10%), liq $64,546->$66,656 (+3.3%, need >=-5%), 5m +130% (need +50..+300), buys/sells 120/54=2.22 (need >=2)
- [[Rule b]] **PASS**: score 14.65 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 23 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +633% 5m +118%, 1h buys/sells 118/50, vol1h/liq 0.93, score 14.65; smart wallets 23 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $267.40 (1% of $64,546 liq = $645.46, cap 5% eq $534.81, 95% cash $10,161.37; binding: cap 5% eq; x0.5 young pool <1h (age 6m) from $534.81); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +118% (need +50..+300), 1h +633% (need <= +3500); F2 PASS vol1h/liq 0.93 (need >=0.82); F3 PASS liq $64,546 (need >=$20k); F4 PASS buys/sells 118/50=2.36 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001071->0.0001128 (+5.3%, need -5%..+10%), liq $64,546->$66,656 (+3.3%, need >=-5%), 5m +130% (need +50..+300), buys/sells 120/54=2.22 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.457e-04; price 1.208e-04) | TP1 leg: sold 50% at 1.381e-04 for $157.32 (P&L $+23.62); total trade P&L $+27.62

## Mistake
None (win +10.3%, $+27.62): Trailing stop hit (runner 15% below peak 1.457e-04; price 1.208e-04) | TP1 leg: sold 50% at 1.381e-04 for $157.32 (P&L $+23.62); total trade P&L $+27.62. trail exit -17.0% from peak 0.0001457 (peak +24.6% vs entry)

## Lesson
What worked: entry score 14.65, liq $64,546; 5m +118% / 1h +633%; vol1h/liq 0.93; 1h buys/sells 118/50; held 9m 56s; trail exit -17.0% from peak 0.0001457 (peak +24.6% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x705a11cb99ee89adcd4be856ed2486bc573e122ebfca10058965a5155492d712
