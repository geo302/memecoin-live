---
trade: 39
run: 2
symbol: "ACR"
name: "ACR🔥"
contract: "0xa8EA335381A622c866d1f0ffc6a3a099eCbB2000"
pair: "0xbea8e77892e3ec07d912665f10cad616c74ace0f455b0ffe4688e508db550ca2"
result: "win"
pnl_usd: 25.101091
pnl_pct: 16.943025
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 5.149e-05; price 3.868e-05) | TP1 leg: sold 50% at 4.801e-05 for $95.92 (P&L $+21.84); total trade P&L $+25.10"
entry_time: "2026-12-07T08:53:36-05:00"
exit_time: "2026-12-07T08:54:14.929748-05:00"
entry_price: 3.7e-05
exit_price: 3.8e-05
usd_in: 148.15
hold_time: "0m 38s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 29630.48
peak_price: 5.1e-05
max_drawdown_pct: -24.879134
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
smart_wallet_count: 34
smart_wallets: ["0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0xec1716d403f5e332848cd6579a5a3888fc732f78", "0x5370a0db324e8abe9c28ff52437dafe3da43e956", "0x3b6745892645f13aa0610dc122c79d3eb5de9786", "0x48caea49c41d37671de2ce92d59ceee3e615b48b", "0xd17d2e870364658918e479174a0c4891d20053d1", "0xd27e43c1e2362d1d988c2f2dbe0e60094a15c4be", "0xf392422365961dc583db9b740e467b87bac1ba22", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x7372bd7c6206d591cdf88671742f94a8ffb032af", "0x60374b8e52ed2fa9b143553320f40f4d30061ce5", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0xfceff75a34afaeef6a29110617a6e9b299d250bd"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T39 ACR

Coin: [[ACR-a8ea2000]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +16.94% ($+25.1011)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +58.86% (need +50..+300), 1h +1059% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] **PASS**: liq $29,630 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 78/23=3.39 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 5.912e-05->6.317e-05 (+6.9%, need -5%..+10%), liq $29,630->$30,783 (+3.9%, need >=-5%), 5m +136% (need +50..+300), buys/sells 83/26=3.19 (need >=2)
- [[Rule b]] **PASS**: score 16.92 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 34 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1059% 5m +58.86%, 1h buys/sells 78/23, vol1h/liq 1.14, score 16.92; smart wallets 34 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $148.15 (1% of $29,630 liq = $296.30, cap 5% eq $527.58, 95% cash $10,023.95; binding: 1% liq; x0.5 young pool <1h (age 8m) from $296.30); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +58.86% (need +50..+300), 1h +1059% (need <= +3500); F2 PASS vol1h/liq 1.14 (need >=0.82); F3 PASS liq $29,630 (need >=$20k); F4 PASS buys/sells 78/23=3.39 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 5.912e-05->6.317e-05 (+6.9%, need -5%..+10%), liq $29,630->$30,783 (+3.9%, need >=-5%), 5m +136% (need +50..+300), buys/sells 83/26=3.19 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 5.149e-05; price 3.868e-05) | TP1 leg: sold 50% at 4.801e-05 for $95.92 (P&L $+21.84); total trade P&L $+25.10

## Mistake
None (win +16.9%, $+25.10): Trailing stop hit (runner 15% below peak 5.149e-05; price 3.868e-05) | TP1 leg: sold 50% at 4.801e-05 for $95.92 (P&L $+21.84); total trade P&L $+25.10. trail exit -24.9% from peak 5.149e-05 (peak +39.8% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #29 closed 4350 min earlier (win)

## Lesson
What worked: entry score 16.92, liq $29,630; 5m +58.86% / 1h +1059%; vol1h/liq 1.14; 1h buys/sells 78/23; held 0m 38s; trail exit -24.9% from peak 5.149e-05 (peak +39.8% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #29 closed 4350 min earlier (win). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xbea8e77892e3ec07d912665f10cad616c74ace0f455b0ffe4688e508db550ca2
