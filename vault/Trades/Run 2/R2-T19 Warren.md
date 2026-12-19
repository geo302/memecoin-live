---
trade: 19
run: 2
symbol: "Warren"
name: "Warren Currency"
contract: "0x89554a1329eA31fe28bF8365E522E01FfB251239"
pair: "0xdf18abf3afc0b708199cb2a2add322c0bbcd47b0dab15beb89afb444582dde19"
result: "win"
pnl_usd: 21.750118
pnl_pct: 10.072763
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 9.080e-05 <= stop 9.146e-05 = entry +2%, armed 22:56:00, runner after TP1) | TP1 leg: sold 50% at 1.074e-04 for $128.80 (P&L $+20.84); total trade P&L $+21.75"
entry_time: "2026-12-01T22:55:57-05:00"
exit_time: "2026-12-01T22:56:09.355112-05:00"
entry_price: 9e-05
exit_price: 9e-05
usd_in: 215.93
hold_time: "0m 12s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 43184.97
peak_price: 0.000107
max_drawdown_pct: -15.499069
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
smart_wallet_count: 33
smart_wallets: ["0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x60374b8e52ed2fa9b143553320f40f4d30061ce5", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0xfceff75a34afaeef6a29110617a6e9b299d250bd", "0x3b6745892645f13aa0610dc122c79d3eb5de9786", "0x5370a0db324e8abe9c28ff52437dafe3da43e956", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0xec1716d403f5e332848cd6579a5a3888fc732f78", "0xf392422365961dc583db9b740e467b87bac1ba22", "0x18b7074174eed20660c4e99db95a89e688a74382", "0x1cbc16ec16a02d7c91bc80219d6be34b8db588a5", "0x88182509a9d00770bc5f3f1d63c8b0ad66ce12a9"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/breakeven"]
---
# R2-T19 Warren

Coin: [[Warren-89551239]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +10.07% ($+21.7501)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +122% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 1.55 (need >=0.82)
- [[Rule F3]] **PASS**: liq $43,185 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 91/36=2.53 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.968e-05->8.388e-05 (+5.3%, need -5%..+10%), liq $43,185->$44,593 (+3.3%, need >=-5%), 5m +108% (need +50..+150), buys/sells 95/41=2.32 (need >=2)
- [[Rule b]] **PASS**: score 15.6 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 33 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +859% 5m +122%, 1h buys/sells 91/36, vol1h/liq 1.55, score 15.6; smart wallets 33 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $215.93 (1% of $43,185 liq = $431.85, cap 5% eq $529.64, 95% cash $10,063.18; binding: 1% liq; x0.5 young pool <1h (age 8m) from $431.85); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +122% (need +50..+150); F2 PASS vol1h/liq 1.55 (need >=0.82); F3 PASS liq $43,185 (need >=$30k); F4 PASS buys/sells 91/36=2.53 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.968e-05->8.388e-05 (+5.3%, need -5%..+10%), liq $43,185->$44,593 (+3.3%, need >=-5%), 5m +108% (need +50..+150), buys/sells 95/41=2.32 (need >=2)

## Exit
Breakeven stop hit (price 9.080e-05 <= stop 9.146e-05 = entry +2%, armed 22:56:00, runner after TP1) | TP1 leg: sold 50% at 1.074e-04 for $128.80 (P&L $+20.84); total trade P&L $+21.75

## Mistake
None (win +10.1%, $+21.75): Breakeven stop hit (price 9.080e-05 <= stop 9.146e-05 = entry +2%, armed 22:56:00, runner after TP1) | TP1 leg: sold 50% at 1.074e-04 for $128.80 (P&L $+20.84); total trade P&L $+21.75. stop gap: market 9.08e-05 was 0.7% below the stop 9.146e-05; filled +10.1% vs planned -10%

## Lesson
What worked: entry score 15.6, liq $43,185; 5m +122% / 1h +859%; vol1h/liq 1.55; 1h buys/sells 91/36; held 0m 12s; stop gap: market 9.08e-05 was 0.7% below the stop 9.146e-05; filled +10.1% vs planned -10%. Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xdf18abf3afc0b708199cb2a2add322c0bbcd47b0dab15beb89afb444582dde19
