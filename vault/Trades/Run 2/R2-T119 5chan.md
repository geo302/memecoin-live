---
trade: 119
run: 2
symbol: "5chan"
name: "5chan"
contract: "0xf2Cfb79392b6f0dbC4E5655B7CA2231A40e088f2"
pair: "0xe44ae84060a054918aa2cd7078177be2afbdf49d3d9af713f8a231024d378da4"
result: "loss"
pnl_usd: -107.28
pnl_pct: -100.0
exit_type: "OTHER"
exit_reason: "Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-26 22:04:35 ET (LP provider 0x7acac71745fbb1f498bb63829ea6964eb626d29f); no verified sell quote after the pull; active liquidity 0 -> remaining 611,776 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]"
entry_time: "2026-12-26T22:04:27-05:00"
exit_time: "2026-12-26T22:04:35-05:00"
entry_price: 0.000175
exit_price: 0.0
usd_in: 107.28
hold_time: "0h 00m 08s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 42915.23
peak_price: 0.000198
max_drawdown_pct: -8.27447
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
smart_wallet_count: 11
smart_wallets: ["0xff5480ec2d51a525b6410da093098e3364c2a464", "0x8e80e2c85158baa671544068d5d743c62806083c", "0x225f159f5ee5aff4c87f989d60f9ffbe56e2f3b1", "0x33b7efa53036b2810a8797f61166af0acb4df7a7", "0x34c9ea2b369c3de4c8b3e68a154271ca3999167e", "0x17b448dff654c5c20a2289da8a6ae30eda665b1d", "0x3c2529042c6e22ac739ec0ba37246ba87cae2b5b", "0xc56310a03ac2708c17103e4177624bb2a78b9c15", "0xf403955c18061427207bc7e600a67176593f9235", "0xd999ee8bef64eda7cb956c1cdf141348dde4de2b", "0x9ee3b1c0658384fb64ebd35d761d020ad7fff2fc"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/other"]
---
# R2-T119 5chan

Coin: [[5chan-f2cf88f2]]  ·  Exit: [[Exit OTHER]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -100.00% ($-107.2800)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +229% (need +50..+300), 1h +229% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.17 (need >=0.82)
- [[Rule F3]] **PASS**: liq $42,915 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 138/65=2.12 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001944->0.0001982 (+2.0%, need -5%..+10%), liq $42,915->$43,337 (+1.0%, need >=-5%), 5m +235% (need +50..+300), buys/sells 146/70=2.09 (need >=2)
- [[Rule b]] **PASS**: score 14.42 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 11 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +229% 5m +229%, 1h buys/sells 138/65, vol1h/liq 1.17, score 14.42; smart wallets 11 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $214.57 (1% of $42,915 liq = $429.15, cap 5% eq $534.71, 95% cash $10,159.52; binding: 1% liq; x0.5 young pool <1h (age 2m) from $429.15); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +229% (need +50..+300), 1h +229% (need <= +3500); F2 PASS vol1h/liq 1.17 (need >=0.82); F3 PASS liq $42,915 (need >=$20k); F4 PASS buys/sells 138/65=2.12 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001944->0.0001982 (+2.0%, need -5%..+10%), liq $42,915->$43,337 (+1.0%, need >=-5%), 5m +235% (need +50..+300), buys/sells 146/70=2.09 (need >=2)

## Exit
Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-26 22:04:35 ET (LP provider 0x7acac71745fbb1f498bb63829ea6964eb626d29f); no verified sell quote after the pull; active liquidity 0 -> remaining 611,776 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]

## Mistake
Loss -100.0% ($-107.28): Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-26 22:04:35 ET (LP provider 0x7acac71745fbb1f498bb63829ea6964eb626d29f); no verified sell quote after the pull; active liquidity 0 -> remaining 611,776 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]. no rule flag tripped. Entry facts: entry score 14.42, liq $42,915; 5m +229% / 1h +229%; vol1h/liq 1.17; 1h buys/sells 138/65; held 0h 00m 08s.

## Lesson
passed every filter; record as profile variance and re-check the profile after 10 more trades. Review: LP was pulled about 8s after entry (mark was +12% at the last quote), so stops, breakeven and the F6 time stop had no chance to act; only a pre-entry LP-owner/lock screen could address this. One trade is not evidence for a rule change.

Lesson topics: [[Lesson - Re-entry and copycat tickers]], [[Lesson - Rugs and liquidity pulls]], [[Lesson - F6 time stop]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xe44ae84060a054918aa2cd7078177be2afbdf49d3d9af713f8a231024d378da4
