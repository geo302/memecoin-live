---
trade: 63
run: 2
symbol: "Crocothy"
name: "Crocothy"
contract: "0x9b38e41D89572C4F4d28Da91Bac0fdAE4D4cafdC"
pair: "0x1ee63d8ad2d48c0bf0059e17ba4da30e4711f1fe7ed1733a9459311d96e7396a"
result: "loss"
pnl_usd: -123.04
pnl_pct: -100.0
exit_type: "OTHER"
exit_reason: "Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-13 04:41:13 ET (LP provider 0x1e909e2a150c8cd4ef1d52fc45ed92c56bf08c93); no verified sell quote after the pull; active liquidity 0 -> remaining 1,193,085 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]"
entry_time: "2026-12-13T04:40:55-05:00"
exit_time: "2026-12-13T04:41:13-05:00"
entry_price: 0.000103
exit_price: 0.0
usd_in: 123.04
hold_time: "0h 00m 18s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 24607.61
peak_price: 0.000103
max_drawdown_pct: -1.572197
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
smart_wallet_count: 24
smart_wallets: ["0x6e322122d4e24512b78a9f480ad7e9399c944401", "0x81a0bdd623168007b1b611787d3054f932dee232", "0x8f8763e650c0b6b15b2ded94868f2355a8d868e7", "0xbcb47a649d572fec98254f0fbbca6850aa1b6bd7", "0x7d5dd36cade1e5d3b0c86bd0536899b422bb4a65", "0xde2e42e2908656bb799ce8d31701cbb372bfe6bc", "0x6684adf4f07db6c160eebe9c5ca97af82f6f868c", "0xd12625e39357e0d7b6160c795d09eefe22889828", "0xccc684f8a02d50e2b20991b22c2a8740b31808ed", "0xfad370a7631b6078078594e8383be6a8e98c2eed", "0x4e40ceacc9d16dad54f90daffd3a7291cacc0884", "0x774c2218a9fc0fe2b6c5cc636becbd90528cc856", "0xc459f2966b943afae1a98bf334a0500795e885ec", "0xe1af86de0e7f660cb6858c144ccc61ef0e1b0fc7", "0x2bee32f1bd120e68c798bcc221412458ef51293e", "0x81997e08df1d5f79388928c84b17dd5ada554a8b", "0xbd84b08fa16a9e6b4769267632eb2509769d6692", "0x1c94eff7ad14358bcd1e0b3baef94b5a5fb5bbbf", "0x97664e66aaa464782da2694ddb31b0619963032d", "0xd507d28ab3b15d738ac558599d5a3a8ccbe28032", "0x42b4a6a5f422b1095a38aff4c237c1195e9143f4", "0xfbae59d731f46b5f52b3cb4f716bb81c86dfe770", "0x6912d362c7f52c2e770a8242616993ab57902d98", "0x6e763820bcc9471b3c297297769f37e7b0ec1b7a"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/other"]
---
# R2-T63 Crocothy

Coin: [[Crocothy-9b38afdc]]  ·  Exit: [[Exit OTHER]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -100.00% ($-123.0400)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +201% (need +50..+300), 1h +547% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] **PASS**: liq $24,608 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 61/30=2.03 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 73s [fresh dexscreener pairs, cf MISS, try 2]: price 0.0001016->0.0001016 (+0.0%, need -5%..+10%), liq $24,608->$24,608 (+0.0%, need >=-5%), 5m +83.33% (need +50..+300), buys/sells 61/30=2.03 (need >=2)
- [[Rule b]] **PASS**: score 14.0 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 24 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +547% 5m +201%, 1h buys/sells 61/30, vol1h/liq 0.94, score 14.0; smart wallets 24 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $123.04 (1% of $24,608 liq = $246.08, cap 5% eq $541.15, 95% cash $10,281.85; binding: 1% liq; x0.5 young pool <1h (age 6m) from $246.08); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +201% (need +50..+300), 1h +547% (need <= +3500); F2 PASS vol1h/liq 0.94 (need >=0.82); F3 PASS liq $24,608 (need >=$20k); F4 PASS buys/sells 61/30=2.03 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 73s [fresh dexscreener pairs, cf MISS, try 2]: price 0.0001016->0.0001016 (+0.0%, need -5%..+10%), liq $24,608->$24,608 (+0.0%, need >=-5%), 5m +83.33% (need +50..+300), buys/sells 61/30=2.03 (need >=2)

## Exit
Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-13 04:41:13 ET (LP provider 0x1e909e2a150c8cd4ef1d52fc45ed92c56bf08c93); no verified sell quote after the pull; active liquidity 0 -> remaining 1,193,085 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]

## Mistake
Loss -100.0% ($-123.04): Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-13 04:41:13 ET (LP provider 0x1e909e2a150c8cd4ef1d52fc45ed92c56bf08c93); no verified sell quote after the pull; active liquidity 0 -> remaining 1,193,085 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]. no rule flag tripped. Entry facts: entry score 14.0, liq $24,608; 5m +201% / 1h +547%; vol1h/liq 0.94; 1h buys/sells 61/30; held 0h 00m 18s.

## Lesson
passed every filter; record as profile variance and re-check the profile after 10 more trades.

Lesson topics: [[Lesson - Rugs and liquidity pulls]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x1ee63d8ad2d48c0bf0059e17ba4da30e4711f1fe7ed1733a9459311d96e7396a
