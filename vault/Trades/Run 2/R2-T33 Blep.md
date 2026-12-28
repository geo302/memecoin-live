---
trade: 33
run: 2
symbol: "Blep"
name: "Blep"
contract: "0xF5bebA8f421A1202199d52782ab4016f788CE391"
pair: "0xe74af8f718a20fa9d052d0ccb7e85fb4c1bbf10e2839729802904e9c3aaaab7f"
result: "loss"
pnl_usd: -13.259548
pnl_pct: -5.778084
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 3.355e-04 <= stop 3.366e-04)"
entry_time: "2026-12-05T22:10:44-05:00"
exit_time: "2026-12-05T22:10:54.271811-05:00"
entry_price: 0.000362
exit_price: 0.000341
usd_in: 229.48
hold_time: "0m 10s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 45895.73
peak_price: 0.000398
max_drawdown_pct: -15.65876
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
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T33 Blep

Coin: [[Blep-f5bee391]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -5.78% ($-13.2595)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +127% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 5.25 (need >=0.82)
- [[Rule F3]] **PASS**: liq $45,896 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 490/211=2.32 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0004038->0.0004157 (+2.9%, need -5%..+10%), liq $45,896->$46,719 (+1.8%, need >=-5%), 5m +115% (need +50..+150), buys/sells 508/223=2.28 (need >=2)
- [[Rule b]] **PASS**: score 16.64 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +24207% 5m +127%, 1h buys/sells 490/211, vol1h/liq 5.25, score 16.64; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $229.48 (1% of $45,896 liq = $458.96, cap 5% eq $524.72, 95% cash $9,969.61; binding: 1% liq; x0.5 young pool <1h (age 16m) from $458.96); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +127% (need +50..+150); F2 PASS vol1h/liq 5.25 (need >=0.82); F3 PASS liq $45,896 (need >=$30k); F4 PASS buys/sells 490/211=2.32 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0004038->0.0004157 (+2.9%, need -5%..+10%), liq $45,896->$46,719 (+1.8%, need >=-5%), 5m +115% (need +50..+150), buys/sells 508/223=2.28 (need >=2)

## Exit
Stop-loss hit (price 3.355e-04 <= stop 3.366e-04)

## Mistake
Loss -5.8% ($-13.26): Stop-loss hit (price 3.355e-04 <= stop 3.366e-04). stop gap: market 0.0003355 was 0.3% below the stop 0.0003366; filled -5.8% vs planned -10%. Entry facts: entry score 16.64, liq $45,896; 5m +127% / 1h +24207%; vol1h/liq 5.25; 1h buys/sells 490/211; held 0m 10s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xe74af8f718a20fa9d052d0ccb7e85fb4c1bbf10e2839729802904e9c3aaaab7f
