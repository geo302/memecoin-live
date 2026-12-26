---
trade: 70
run: 2
symbol: "CRANK"
name: "cranked"
contract: "0xb20000000000000000000080f2287E92Baf37800"
pair: "0x20d8a779a397ba2be057f338ee61ffdf489facd966553917dfe6d6ca9a7c0c9e"
result: "win"
pnl_usd: 30.293722
pnl_pct: 12.630805
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.267e-04; price 9.983e-05) | TP1 leg: sold 50% at 1.145e-04 for $144.35 (P&L $+24.43); total trade P&L $+30.29"
entry_time: "2026-12-14T09:21:03-05:00"
exit_time: "2026-12-14T09:22:19.602161-05:00"
entry_price: 9.5e-05
exit_price: 9.9e-05
usd_in: 239.84
hold_time: "1m 16s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 47969.08
peak_price: 0.000127
max_drawdown_pct: -21.215162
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
smart_wallet_count: 30
smart_wallets: ["0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x3b6745892645f13aa0610dc122c79d3eb5de9786", "0x5370a0db324e8abe9c28ff52437dafe3da43e956", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xec1716d403f5e332848cd6579a5a3888fc732f78", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0x47a63bcb60b6a6947d47eedc60208d36418d5f41", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x7372bd7c6206d591cdf88671742f94a8ffb032af", "0x60374b8e52ed2fa9b143553320f40f4d30061ce5", "0x18b7074174eed20660c4e99db95a89e688a74382", "0x1cbc16ec16a02d7c91bc80219d6be34b8db588a5"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T70 CRANK

Coin: [[CRANK-b2007800]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +12.63% ($+30.2937)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +116% (need +50..+300), 1h +820% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.30 (need >=0.82)
- [[Rule F3]] **PASS**: liq $47,969 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 121/50=2.42 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 8.701e-05->9.122e-05 (+4.8%, need -5%..+10%), liq $47,969->$49,301 (+2.8%, need >=-5%), 5m +127% (need +50..+300), buys/sells 130/53=2.45 (need >=2)
- [[Rule b]] **PASS**: score 15.14 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 30 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +820% 5m +116%, 1h buys/sells 121/50, vol1h/liq 1.30, score 15.14; smart wallets 30 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $239.84 (1% of $47,969 liq = $479.69, cap 5% eq $531.17, 95% cash $10,092.31; binding: 1% liq; x0.5 young pool <1h (age 7m) from $479.69); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +116% (need +50..+300), 1h +820% (need <= +3500); F2 PASS vol1h/liq 1.30 (need >=0.82); F3 PASS liq $47,969 (need >=$20k); F4 PASS buys/sells 121/50=2.42 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 8.701e-05->9.122e-05 (+4.8%, need -5%..+10%), liq $47,969->$49,301 (+2.8%, need >=-5%), 5m +127% (need +50..+300), buys/sells 130/53=2.45 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.267e-04; price 9.983e-05) | TP1 leg: sold 50% at 1.145e-04 for $144.35 (P&L $+24.43); total trade P&L $+30.29

## Mistake
None (win +12.6%, $+30.29): Trailing stop hit (runner 15% below peak 1.267e-04; price 9.983e-05) | TP1 leg: sold 50% at 1.145e-04 for $144.35 (P&L $+24.43); total trade P&L $+30.29. trail exit -21.2% from peak 0.0001267 (peak +33.8% vs entry)

## Lesson
What worked: entry score 15.14, liq $47,969; 5m +116% / 1h +820%; vol1h/liq 1.3; 1h buys/sells 121/50; held 1m 16s; trail exit -21.2% from peak 0.0001267 (peak +33.8% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x20d8a779a397ba2be057f338ee61ffdf489facd966553917dfe6d6ca9a7c0c9e
