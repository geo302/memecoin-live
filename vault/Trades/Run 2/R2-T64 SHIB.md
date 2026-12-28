---
trade: 64
run: 2
symbol: "SHIB"
name: "SHIBA INU"
contract: "0x221b2fBF7b365f0E35170331e34ae217e96e664c"
pair: "0x3f377ce82fe946bd2ef10c028c5a52f703efa5602564a54ec2dc93e345d8304e"
result: "loss"
pnl_usd: -125.33
pnl_pct: -100.0
exit_type: "OTHER"
exit_reason: "Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-13 06:09:31 ET (LP provider 0x019b9e0432d3394f1867ccea4998449186aec41f); no verified sell quote after the pull; active liquidity 0 -> remaining 1,157,552 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]"
entry_time: "2026-12-13T06:08:37-05:00"
exit_time: "2026-12-13T06:09:31-05:00"
entry_price: 0.000108
exit_price: 0.0
usd_in: 125.33
hold_time: "0h 00m 54s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 25064.79
peak_price: 0.000108
max_drawdown_pct: -1.636262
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
smart_wallet_count: 20
smart_wallets: ["0xfbae59d731f46b5f52b3cb4f716bb81c86dfe770", "0x1c94eff7ad14358bcd1e0b3baef94b5a5fb5bbbf", "0xde2e42e2908656bb799ce8d31701cbb372bfe6bc", "0xccc684f8a02d50e2b20991b22c2a8740b31808ed", "0x774c2218a9fc0fe2b6c5cc636becbd90528cc856", "0xbd84b08fa16a9e6b4769267632eb2509769d6692", "0xc459f2966b943afae1a98bf334a0500795e885ec", "0x2bee32f1bd120e68c798bcc221412458ef51293e", "0xa6ddec18293011cbbb78bb46dfabdbaf573f5306", "0xd12625e39357e0d7b6160c795d09eefe22889828", "0x42b4a6a5f422b1095a38aff4c237c1195e9143f4", "0xa3db7d6386bf0a223e9a98b916dece389085e02a", "0xbcb47a649d572fec98254f0fbbca6850aa1b6bd7", "0x81a0bdd623168007b1b611787d3054f932dee232", "0xd7392ad90e86f87a895eda2a1412d2a70ce160be", "0xd507d28ab3b15d738ac558599d5a3a8ccbe28032", "0xfad370a7631b6078078594e8383be6a8e98c2eed", "0x6e322122d4e24512b78a9f480ad7e9399c944401", "0x6912d362c7f52c2e770a8242616993ab57902d98", "0x81997e08df1d5f79388928c84b17dd5ada554a8b"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/other"]
---
# R2-T64 SHIB

Coin: [[SHIB-221b664c]]  ·  Exit: [[Exit OTHER]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -100.00% ($-125.3300)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +298% (need +50..+300), 1h +585% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.53 (need >=0.82)
- [[Rule F3]] **PASS**: liq $25,065 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 82/41=2.00 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001065->0.0001065 (+0.0%, need -5%..+10%), liq $25,065->$25,065 (+0.0%, need >=-5%), 5m +103% (need +50..+300), buys/sells 82/41=2.00 (need >=2)
- [[Rule b]] **PASS**: score 14.53 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 20 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +585% 5m +298%, 1h buys/sells 82/41, vol1h/liq 1.53, score 14.53; smart wallets 20 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $125.33 (1% of $25,065 liq = $250.65, cap 5% eq $535.00, 95% cash $10,164.96; binding: 1% liq; x0.5 young pool <1h (age 6m) from $250.65); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +298% (need +50..+300), 1h +585% (need <= +3500); F2 PASS vol1h/liq 1.53 (need >=0.82); F3 PASS liq $25,065 (need >=$20k); F4 PASS buys/sells 82/41=2.00 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001065->0.0001065 (+0.0%, need -5%..+10%), liq $25,065->$25,065 (+0.0%, need >=-5%), 5m +103% (need +50..+300), buys/sells 82/41=2.00 (need >=2)

## Exit
Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-13 06:09:31 ET (LP provider 0x019b9e0432d3394f1867ccea4998449186aec41f); no verified sell quote after the pull; active liquidity 0 -> remaining 1,157,552 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]

## Mistake
Loss -100.0% ($-125.33): Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-13 06:09:31 ET (LP provider 0x019b9e0432d3394f1867ccea4998449186aec41f); no verified sell quote after the pull; active liquidity 0 -> remaining 1,157,552 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]. no rule flag tripped. Entry facts: entry score 14.53, liq $25,065; 5m +298% / 1h +585%; vol1h/liq 1.53; 1h buys/sells 82/41; held 0h 00m 54s.

## Lesson
passed every filter; record as profile variance and re-check the profile after 10 more trades.

Lesson topics: [[Lesson - Rugs and liquidity pulls]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x3f377ce82fe946bd2ef10c028c5a52f703efa5602564a54ec2dc93e345d8304e
