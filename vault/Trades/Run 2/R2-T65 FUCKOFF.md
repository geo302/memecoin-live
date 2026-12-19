---
trade: 65
run: 2
symbol: "FUCKOFF"
name: "fuckoff hq"
contract: "0xFB478d1d73A7811F68498552f77551DC945C8e4b"
pair: "0xea19e298a710ca2099126d42b8a08d3453b37ac1a1bf5ae34c915e3e8b1e4ea7"
result: "loss"
pnl_usd: -57.48
pnl_pct: -100.0
exit_type: "OTHER"
exit_reason: "Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-13 08:11:05 ET (LP provider 0xf581c0e976c65c2956d24285592a039ee31ce8d7); no verified sell quote after the pull; active liquidity 0 -> remaining 634,384 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]"
entry_time: "2026-12-13T08:10:20-05:00"
exit_time: "2026-12-13T08:11:05-05:00"
entry_price: 9.1e-05
exit_price: 0.0
usd_in: 57.48
hold_time: "0h 00m 45s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 22992.74
peak_price: 9.1e-05
max_drawdown_pct: -1.087117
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
smart_wallets: ["0x6684adf4f07db6c160eebe9c5ca97af82f6f868c", "0xd7392ad90e86f87a895eda2a1412d2a70ce160be", "0xfad370a7631b6078078594e8383be6a8e98c2eed", "0x97664e66aaa464782da2694ddb31b0619963032d", "0xbcb47a649d572fec98254f0fbbca6850aa1b6bd7", "0x81a0bdd623168007b1b611787d3054f932dee232", "0xc8abe77da874e049eed85eedacbc200a07c515d1", "0x81997e08df1d5f79388928c84b17dd5ada554a8b", "0x7d5dd36cade1e5d3b0c86bd0536899b422bb4a65", "0x6912d362c7f52c2e770a8242616993ab57902d98", "0x8f8763e650c0b6b15b2ded94868f2355a8d868e7", "0xa6ddec18293011cbbb78bb46dfabdbaf573f5306", "0x2a263f50e7a0377faad23bf1f7fdb703d6e870fa", "0x6e763820bcc9471b3c297297769f37e7b0ec1b7a", "0x6e322122d4e24512b78a9f480ad7e9399c944401", "0xfbae59d731f46b5f52b3cb4f716bb81c86dfe770", "0xa3db7d6386bf0a223e9a98b916dece389085e02a", "0x42b4a6a5f422b1095a38aff4c237c1195e9143f4", "0xd507d28ab3b15d738ac558599d5a3a8ccbe28032", "0xa2aec0da95a867014706e91cbe8a868c5cc0d277", "0x774c2218a9fc0fe2b6c5cc636becbd90528cc856", "0xc459f2966b943afae1a98bf334a0500795e885ec", "0x4e40ceacc9d16dad54f90daffd3a7291cacc0884"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/other"]
---
# R2-T65 FUCKOFF

Coin: [[FUCKOFF-fb478e4b]]  ·  Exit: [[Exit OTHER]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -100.00% ($-57.4800)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +209% (need +50..+300), 1h +477% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] **PASS**: liq $22,993 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 61/29=2.10 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 8.965e-05->8.965e-05 (+0.0%, need -5%..+10%), liq $22,993->$22,993 (+0.0%, need >=-5%), 5m +69.36% (need +50..+300), buys/sells 61/29=2.10 (need >=2)
- [[Rule b]] **PASS**: score 14.19 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 23 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +477% 5m +209%, 1h buys/sells 61/29, vol1h/liq 0.99, score 14.19; smart wallets 23 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $114.97 (1% of $22,993 liq = $229.93, cap 5% eq $528.73, 95% cash $10,045.90; binding: 1% liq; x0.5 young pool <1h (age 6m) from $229.93); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +209% (need +50..+300), 1h +477% (need <= +3500); F2 PASS vol1h/liq 0.99 (need >=0.82); F3 PASS liq $22,993 (need >=$20k); F4 PASS buys/sells 61/29=2.10 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 8.965e-05->8.965e-05 (+0.0%, need -5%..+10%), liq $22,993->$22,993 (+0.0%, need >=-5%), 5m +69.36% (need +50..+300), buys/sells 61/29=2.10 (need >=2)

## Exit
Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-13 08:11:05 ET (LP provider 0xf581c0e976c65c2956d24285592a039ee31ce8d7); no verified sell quote after the pull; active liquidity 0 -> remaining 634,384 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]

## Mistake
Loss -100.0% ($-57.48): Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-13 08:11:05 ET (LP provider 0xf581c0e976c65c2956d24285592a039ee31ce8d7); no verified sell quote after the pull; active liquidity 0 -> remaining 634,384 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure]. no rule flag tripped. Entry facts: entry score 14.19, liq $22,993; 5m +209% / 1h +477%; vol1h/liq 0.99; 1h buys/sells 61/29; held 0h 00m 45s.

## Lesson
passed every filter; record as profile variance and re-check the profile after 10 more trades.

Lesson topics: [[Lesson - Rugs and liquidity pulls]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xea19e298a710ca2099126d42b8a08d3453b37ac1a1bf5ae34c915e3e8b1e4ea7
