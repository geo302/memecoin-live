---
trade: 41
run: 2
symbol: "DSUP"
name: "Doge Supreme"
contract: "0xf8A530397624F042e38eB693831e36F6F697929b"
pair: "0x9bd586b2a376bc1a04b8d81252093ad825a61086377291352e19a641dd265ed7"
result: "loss"
pnl_usd: -37.639866
pnl_pct: -26.831955
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 4.030e-05 <= stop 5.085e-05)"
entry_time: "2026-12-07T16:13:24-05:00"
exit_time: "2026-12-07T16:14:21.310849-05:00"
entry_price: 5.5e-05
exit_price: 4e-05
usd_in: 140.28
hold_time: "0m 57s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 28054.9
peak_price: 5.6e-05
max_drawdown_pct: -28.35196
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
smart_wallet_count: 0
smart_wallets: []
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T41 DSUP

Coin: [[DSUP-f8a5929b]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -26.83% ($-37.6399)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +189% (need +50..+300), 1h +951% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] **PASS**: liq $28,055 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 97/41=2.37 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.359e-05->5.117e-05 (-4.5%, need -5%..+10%), liq $28,055->$27,377 (-2.4%, need >=-5%), 5m +128% (need +50..+300), buys/sells 98/43=2.28 (need >=2)
- [[Rule b]] **PASS**: score 14.64 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +951% 5m +189%, 1h buys/sells 97/41, vol1h/liq 0.91, score 14.64; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $140.28 (1% of $28,055 liq = $280.55, cap 5% eq $528.25, 95% cash $10,036.81; binding: 1% liq; x0.5 young pool <1h (age 8m) from $280.55); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +189% (need +50..+300), 1h +951% (need <= +3500); F2 PASS vol1h/liq 0.91 (need >=0.82); F3 PASS liq $28,055 (need >=$20k); F4 PASS buys/sells 97/41=2.37 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.359e-05->5.117e-05 (-4.5%, need -5%..+10%), liq $28,055->$27,377 (-2.4%, need >=-5%), 5m +128% (need +50..+300), buys/sells 98/43=2.28 (need >=2)

## Exit
Stop-loss hit (price 4.030e-05 <= stop 5.085e-05)

## Mistake
Loss -26.8% ($-37.64): Stop-loss hit (price 4.030e-05 <= stop 5.085e-05). stop gap: market 4.03e-05 was 20.7% below the stop 5.085e-05; filled -26.8% vs planned -10%. Entry facts: entry score 14.64, liq $28,055; 5m +189% / 1h +951%; vol1h/liq 0.91; 1h buys/sells 97/41; held 0m 57s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x9bd586b2a376bc1a04b8d81252093ad825a61086377291352e19a641dd265ed7
