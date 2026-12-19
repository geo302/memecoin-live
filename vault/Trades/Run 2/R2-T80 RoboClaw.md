---
trade: 80
run: 2
symbol: "RoboClaw"
name: "RoboClaw"
contract: "0xd52494D838C540893C5390f5a0B9593F747eeba3"
pair: "0x01b0461fc75e18e85375060f9a8d52dd0694bb4571c28b8a80babe30a3a1e216"
result: "loss"
pnl_usd: -40.96021
pnl_pct: -26.217891
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 3.657e-07 <= stop 4.380e-07)"
entry_time: "2026-12-18T06:24:16-05:00"
exit_time: "2026-12-18T06:26:45.229436-05:00"
entry_price: 0.0
exit_price: 0.0
usd_in: 156.23
hold_time: "2m 29s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 31246.17
peak_price: 0.0
max_drawdown_pct: -22.366024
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
smart_wallet_count: 10
smart_wallets: ["0x422a09ac3dc3ad6e88452d849fc485ac9e166712", "0x4d7a5ef0471429970757b5f2eeacf9a31427c210", "0xee808f076b1f48c6835b8613f76574f5965edd1d", "0x0f599666a7a0b7cce79bd60e9978269c9da66be6", "0xaaf79e3aa46d79f565dded3cc15303c527c6ca9c", "0x42dd8dc54035493dadf5948d0d260ccc4a1fe0cf", "0x9c8d1fb0ddc7f2ba41616ae6011f6c248aa185a4", "0x2e76aeab6a16c380e64ab26af30d493c99a00000", "0x02bd7b653e0cf270336f35e0c34396759cb74e08", "0x85b605b47a5323912615cb8af834bb1c4716b794"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T80 RoboClaw

Coin: [[RoboClaw-d524eba3]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -26.22% ($-40.9602)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +225% (need +50..+300), 1h +225% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] **PASS**: liq $31,246 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 314/116=2.71 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 4.143e-07->4.183e-07 (+1.0%, need -5%..+10%), liq $31,246->$31,476 (+0.7%, need >=-5%), 5m +229% (need +50..+300), buys/sells 317/116=2.73 (need >=2)
- [[Rule b]] **PASS**: score 15.49 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 10 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +225% 5m +225%, 1h buys/sells 314/116, vol1h/liq 1.08, score 15.49; smart wallets 10 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $156.23 (1% of $31,246 liq = $312.46, cap 5% eq $535.05, 95% cash $10,166.01; binding: 1% liq; x0.5 young pool <1h (age 3m) from $312.46); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +225% (need +50..+300), 1h +225% (need <= +3500); F2 PASS vol1h/liq 1.08 (need >=0.82); F3 PASS liq $31,246 (need >=$20k); F4 PASS buys/sells 314/116=2.71 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 4.143e-07->4.183e-07 (+1.0%, need -5%..+10%), liq $31,246->$31,476 (+0.7%, need >=-5%), 5m +229% (need +50..+300), buys/sells 317/116=2.73 (need >=2)

## Exit
Stop-loss hit (price 3.657e-07 <= stop 4.380e-07)

## Mistake
Loss -26.2% ($-40.96): Stop-loss hit (price 3.657e-07 <= stop 4.380e-07). stop gap: market 3.657e-07 was 16.5% below the stop 4.38e-07; filled -26.2% vs planned -10%. Entry facts: entry score 15.49, liq $31,246; 5m +225% / 1h +225%; vol1h/liq 1.08; 1h buys/sells 314/116; held 2m 29s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x01b0461fc75e18e85375060f9a8d52dd0694bb4571c28b8a80babe30a3a1e216
