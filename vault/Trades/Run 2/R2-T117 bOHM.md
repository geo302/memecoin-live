---
trade: 117
run: 2
symbol: "bOHM"
name: "bOHM"
contract: "0x5112185b21Aa4c617718f7CD34Dd4B68A1381F17"
pair: "0x9475654a8847cf320e6b25b7ff823d675c293e7d52b47955a5b08b039cf6fc79"
result: "loss"
pnl_usd: -0.253308
pnl_pct: -0.234784
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 7.188e-05 <= stop 7.320e-05 = entry +2%, armed 19:29:08)"
entry_time: "2026-12-25T19:28:48-05:00"
exit_time: "2026-12-25T19:31:06.396042-05:00"
entry_price: 7.2e-05
exit_price: 7.2e-05
usd_in: 107.89
hold_time: "2m 18s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 43154.61
peak_price: 8.4e-05
max_drawdown_pct: -14.064546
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
smart_wallet_count: 19
smart_wallets: ["0x0a9e06daa1e3c35405f526a2af2fda60971f0a64", "0x4d2554659fa2ef60e084e7f0c0d6bc00fab01bb6", "0x7ede547ecc261530d2544f4d0f11e553e4761f38", "0x8d054c62f000c5e72d685640e565d1438a305900", "0x1ae63874171505044994810e1f2b98901885553e", "0x4c160a0eb2b80a7744fd59cd23028ad19faf0a92", "0xf504d52e00cacf997482955971246c67cb8ab2dc", "0x06540a2c50d7db60b5cc1e62431661bbb047c817", "0xd202aa1c878e5e4b722831c5892655fe20514205", "0x66f091549a31fa15a03ba995bbe0dc7b150429c8", "0xfa353e39849c81abea3fe4578d068af998a9274d", "0xa4a5fc8f7e7d2560742a8fc6dbce4123c5d2dd30", "0x64d1fca797c1706e1563b4f0f5c0a8c591dada3a", "0x7bac3775b12b54047e6ea0ce8b561fb13986a690", "0x5f2d6d62cc7c075eba67f3511cf9ddf2e7fa71f7", "0x06d7d1f36190db2f98c0adbe0e3cadc986429227", "0x6dcf26674ca82776cbe3fd3246d075b987df4a91", "0xec850eaa37b06377742a4bd7aa83b243f71b2e8e", "0x49aebadb01534a5000cfcb5a43010479bfad881a"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/breakeven"]
---
# R2-T117 bOHM

Coin: [[bOHM-51121f17]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -0.23% ($-0.2533)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +98.97% (need +50..+300), 1h +498% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] **PASS**: liq $43,155 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 99/49=2.02 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.632e-05->6.975e-05 (+5.2%, need -5%..+10%), liq $43,155->$44,526 (+3.2%, need >=-5%), 5m +125% (need +50..+300), buys/sells 101/49=2.06 (need >=2)
- [[Rule b]] **PASS**: score 13.95 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 19 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +498% 5m +98.97%, 1h buys/sells 99/49, vol1h/liq 0.91, score 13.95; smart wallets 19 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $215.78 (1% of $43,155 liq = $431.55, cap 5% eq $535.53, 95% cash $10,174.99; binding: 1% liq; x0.5 young pool <1h (age 6m) from $431.55); honeypot: not indexed (HTTP 521 None) | GATE ALL PASS: F1 PASS 5m +98.97% (need +50..+300), 1h +498% (need <= +3500); F2 PASS vol1h/liq 0.91 (need >=0.82); F3 PASS liq $43,155 (need >=$20k); F4 PASS buys/sells 99/49=2.02 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.632e-05->6.975e-05 (+5.2%, need -5%..+10%), liq $43,155->$44,526 (+3.2%, need >=-5%), 5m +125% (need +50..+300), buys/sells 101/49=2.06 (need >=2)

## Exit
Breakeven stop hit (price 7.188e-05 <= stop 7.320e-05 = entry +2%, armed 19:29:08)

## Mistake
Loss -0.2% ($-0.25): Breakeven stop hit (price 7.188e-05 <= stop 7.320e-05 = entry +2%, armed 19:29:08). stop gap: market 7.188e-05 was 1.8% below the stop 7.32e-05; filled -0.2% vs planned -10%; gave back a +16.6% peak and closed at a loss. Entry facts: entry score 13.95, liq $43,155; 5m +98.97% / 1h +498%; vol1h/liq 0.91; 1h buys/sells 99/49; held 2m 18s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap; trail armed at +15% with an 8% width still lost money; consider a breakeven stop once +15% is reached.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x9475654a8847cf320e6b25b7ff823d675c293e7d52b47955a5b08b039cf6fc79
