---
trade: 56
run: 2
symbol: "FLOW"
name: "Ownflow"
contract: "0xb20000000000000000000080914c03F56eb62496"
pair: "0x0f38a7315f50d038ca0f7c21d3f114281812b867b0c19048235ce84b45b3c408"
result: "loss"
pnl_usd: -37.360316
pnl_pct: -16.235145
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 5.850e-05 <= stop 6.447e-05)"
entry_time: "2026-12-11T10:28:40-05:00"
exit_time: "2026-12-11T10:28:49.498719-05:00"
entry_price: 6.9e-05
exit_price: 5.8e-05
usd_in: 230.12
hold_time: "0m 09s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 46023.65
peak_price: 7.1e-05
max_drawdown_pct: -17.669333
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
smart_wallet_count: 32
smart_wallets: ["0x71a422fc56e9c3035632181795a7123b2f4afea0", "0x7c70670cf6b7d43bc8b50a9928f25d860d42d14d", "0x80e8c299c36ce8b78496d0a1479d2c6c589d8d61", "0x592dfe8347151b7c2852b3d2a2adab6ed3132fa2", "0x28af7737ff7fc80cf7a4dd76504f48dbae3feecb", "0x49ca2a10fd75a94dfce0a66f535e7046dafc882d", "0xf504d52e00cacf997482955971246c67cb8ab2dc", "0x06540a2c50d7db60b5cc1e62431661bbb047c817", "0x0a9e06daa1e3c35405f526a2af2fda60971f0a64", "0x4d2554659fa2ef60e084e7f0c0d6bc00fab01bb6", "0x7ede547ecc261530d2544f4d0f11e553e4761f38", "0x8d054c62f000c5e72d685640e565d1438a305900", "0xc12361a69b96a6e4032f00c0f040d528538f940f", "0xa4a5fc8f7e7d2560742a8fc6dbce4123c5d2dd30", "0x64d1fca797c1706e1563b4f0f5c0a8c591dada3a", "0x10ee5881b0b1e0643d63b26b75ef6e9df15cdd08", "0x4dd701ac11f02837dd3c6b236de7994f3f794fb7", "0x6372521ee28648b9b39044d24f6e22e7f481efac", "0x7bac3775b12b54047e6ea0ce8b561fb13986a690", "0x5f2d6d62cc7c075eba67f3511cf9ddf2e7fa71f7", "0x0cbae825ed1673bea739fb66e5f15562fdaba375", "0xec850eaa37b06377742a4bd7aa83b243f71b2e8e", "0x49aebadb01534a5000cfcb5a43010479bfad881a", "0x16c8605bd94cd1e523997ec5516e431052f395f7", "0xcd9801c801dbe5b5b4c5d459ca09008ed88a1788", "0xee90934f860332a66622006452fb9ae211cedd7f", "0x06d7d1f36190db2f98c0adbe0e3cadc986429227", "0x7ae6fe4af15b68ba8d851066d176af5fdbca4180", "0xa2f3b0a218e15299f4f3b375a02b2f6397c54def", "0xc0bbb49ee88afc4b1e6b98ab282a059670889d01", "0x8fa608337c21f3cdca7e2182d0cc0554a9eb71df", "0x51c033f09f570d65de9e1a558099646b5a7e2922"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T56 FLOW

Coin: [[FLOW-b2002496]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -16.24% ($-37.3603)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +72.44% (need +50..+300), 1h +349% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] **PASS**: liq $46,024 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 81/37=2.19 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.365e-05->6.229e-05 (-2.1%, need -5%..+10%), liq $46,024->$45,361 (-1.4%, need >=-5%), 5m +57.89% (need +50..+300), buys/sells 83/39=2.13 (need >=2)
- [[Rule b]] **PASS**: score 14.2 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 32 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +349% 5m +72.44%, 1h buys/sells 81/37, vol1h/liq 0.82, score 14.2; smart wallets 32 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $230.12 (1% of $46,024 liq = $460.24, cap 5% eq $532.34, 95% cash $10,114.50; binding: 1% liq; x0.5 young pool <1h (age 10m) from $460.24); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +72.44% (need +50..+300), 1h +349% (need <= +3500); F2 PASS vol1h/liq 0.82 (need >=0.82); F3 PASS liq $46,024 (need >=$20k); F4 PASS buys/sells 81/37=2.19 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.365e-05->6.229e-05 (-2.1%, need -5%..+10%), liq $46,024->$45,361 (-1.4%, need >=-5%), 5m +57.89% (need +50..+300), buys/sells 83/39=2.13 (need >=2)

## Exit
Stop-loss hit (price 5.850e-05 <= stop 6.447e-05)

## Mistake
Loss -16.2% ($-37.36): Stop-loss hit (price 5.850e-05 <= stop 6.447e-05). stop gap: market 5.85e-05 was 9.3% below the stop 6.447e-05; filled -16.2% vs planned -10%. Entry facts: entry score 14.2, liq $46,024; 5m +72.44% / 1h +349%; vol1h/liq 0.82; 1h buys/sells 81/37; held 0m 09s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x0f38a7315f50d038ca0f7c21d3f114281812b867b0c19048235ce84b45b3c408
