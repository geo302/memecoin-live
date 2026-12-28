---
trade: 37
run: 2
symbol: "ABR"
name: "American Bitcoin Reserve"
contract: "0x65d88661B1b966088B7925D51c751cB682a619F6"
pair: "0x7cbc6691629c204d0c0bcc6a26299c86b22c7fdb6141f741d744da9e481a8c48"
result: "win"
pnl_usd: 54.265984
pnl_pct: 34.123111
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.274e-06; price 1.014e-06) | TP1 leg: sold 50% at 7.943e-07 for $93.76 (P&L $+14.25); total trade P&L $+54.27"
entry_time: "2026-12-06T22:31:25-05:00"
exit_time: "2026-12-06T22:35:24.019820-05:00"
entry_price: 1e-06
exit_price: 1e-06
usd_in: 159.03
hold_time: "3m 59s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 31807.43
peak_price: 1e-06
max_drawdown_pct: -20.421268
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
smart_wallet_count: 28
smart_wallets: ["0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x5370a0db324e8abe9c28ff52437dafe3da43e956", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0xec1716d403f5e332848cd6579a5a3888fc732f78", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0x47a63bcb60b6a6947d47eedc60208d36418d5f41", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0xfceff75a34afaeef6a29110617a6e9b299d250bd"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T37 ABR

Coin: [[ABR-65d819f6]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +34.12% ($+54.2660)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +112% (need +50..+300), 1h +793% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.28 (need >=0.82)
- [[Rule F3]] **PASS**: liq $31,807 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 74/31=2.39 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.053e-07->6.562e-07 (+8.4%, need -5%..+10%), liq $31,807->$33,376 (+4.9%, need >=-5%), 5m +78.46% (need +50..+300), buys/sells 78/33=2.36 (need >=2)
- [[Rule b]] **PASS**: score 15.05 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 28 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +793% 5m +112%, 1h buys/sells 74/31, vol1h/liq 1.28, score 15.05; smart wallets 28 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $159.03 (1% of $31,807 liq = $318.07, cap 5% eq $522.08, 95% cash $9,919.60; binding: 1% liq; x0.5 young pool <1h (age 7m) from $318.07); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +112% (need +50..+300), 1h +793% (need <= +3500); F2 PASS vol1h/liq 1.28 (need >=0.82); F3 PASS liq $31,807 (need >=$20k); F4 PASS buys/sells 74/31=2.39 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.053e-07->6.562e-07 (+8.4%, need -5%..+10%), liq $31,807->$33,376 (+4.9%, need >=-5%), 5m +78.46% (need +50..+300), buys/sells 78/33=2.36 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.274e-06; price 1.014e-06) | TP1 leg: sold 50% at 7.943e-07 for $93.76 (P&L $+14.25); total trade P&L $+54.27

## Mistake
None (win +34.1%, $+54.27): Trailing stop hit (runner 15% below peak 1.274e-06; price 1.014e-06) | TP1 leg: sold 50% at 7.943e-07 for $93.76 (P&L $+14.25); total trade P&L $+54.27. trail exit -20.4% from peak 1.274e-06 (peak +90.0% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #15 closed 8501 min earlier (TP win)

## Lesson
What worked: entry score 15.05, liq $31,807; 5m +112% / 1h +793%; vol1h/liq 1.28; 1h buys/sells 74/31; held 3m 59s; trail exit -20.4% from peak 1.274e-06 (peak +90.0% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #15 closed 8501 min earlier (TP win). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x7cbc6691629c204d0c0bcc6a26299c86b22c7fdb6141f741d744da9e481a8c48
