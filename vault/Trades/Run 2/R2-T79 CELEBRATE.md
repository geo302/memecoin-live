---
trade: 79
run: 2
symbol: "CELEBRATE"
name: "Celebration Hub"
contract: "0x5AD09515A6c4d3Effe7518C90d75f3C4Eef15e89"
pair: "0x3204b3af0ba775e4d3cbec27e9fc94ef57e7ec46ff65714078f14880805a30ca"
result: "loss"
pnl_usd: -9.619779
pnl_pct: -4.876947
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 8.766e-05 <= stop 9.322e-05 = entry +2%, armed 12:43:57)"
entry_time: "2026-12-17T12:43:19-05:00"
exit_time: "2026-12-17T12:43:57.639406-05:00"
entry_price: 9.1e-05
exit_price: 8.7e-05
usd_in: 197.25
hold_time: "0m 38s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 39449.15
peak_price: 0.000103
max_drawdown_pct: -15.104132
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
smart_wallet_count: 18
smart_wallets: ["0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0xec1716d403f5e332848cd6579a5a3888fc732f78", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x3b6745892645f13aa0610dc122c79d3eb5de9786", "0x5370a0db324e8abe9c28ff52437dafe3da43e956", "0xf392422365961dc583db9b740e467b87bac1ba22"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/breakeven"]
---
# R2-T79 CELEBRATE

Coin: [[CELEBRATE-5ad05e89]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -4.88% ($-9.6198)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +89.83% (need +50..+300), 1h +1073% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.55 (need >=0.82)
- [[Rule F3]] **PASS**: liq $39,449 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 121/56=2.16 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.907e-05->8.087e-05 (+2.3%, need -5%..+10%), liq $39,449->$39,914 (+1.2%, need >=-5%), 5m +94.17% (need +50..+300), buys/sells 124/58=2.14 (need >=2)
- [[Rule b]] **PASS**: score 14.88 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 18 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1073% 5m +89.83%, 1h buys/sells 121/56, vol1h/liq 1.55, score 14.88; smart wallets 18 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $197.25 (1% of $39,449 liq = $394.49, cap 5% eq $535.53, 95% cash $10,175.15; binding: 1% liq; x0.5 young pool <1h (age 6m) from $394.49); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +89.83% (need +50..+300), 1h +1073% (need <= +3500); F2 PASS vol1h/liq 1.55 (need >=0.82); F3 PASS liq $39,449 (need >=$20k); F4 PASS buys/sells 121/56=2.16 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.907e-05->8.087e-05 (+2.3%, need -5%..+10%), liq $39,449->$39,914 (+1.2%, need >=-5%), 5m +94.17% (need +50..+300), buys/sells 124/58=2.14 (need >=2)

## Exit
Breakeven stop hit (price 8.766e-05 <= stop 9.322e-05 = entry +2%, armed 12:43:57)

## Mistake
Loss -4.9% ($-9.62): Breakeven stop hit (price 8.766e-05 <= stop 9.322e-05 = entry +2%, armed 12:43:57). stop gap: market 8.766e-05 was 6.0% below the stop 9.322e-05; filled -4.9% vs planned -10%. Entry facts: entry score 14.88, liq $39,449; 5m +89.83% / 1h +1073%; vol1h/liq 1.55; 1h buys/sells 121/56; held 0m 38s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x3204b3af0ba775e4d3cbec27e9fc94ef57e7ec46ff65714078f14880805a30ca
