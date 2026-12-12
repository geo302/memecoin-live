---
trade: 13
run: 2
symbol: "ABR"
name: "American Bitcoin Reserve"
contract: "0x5A86327A4459CA3a0975fcd6F88D009B0bfd9b61"
pair: "0x40b2a8091f9ea5954e42137a2d7ab798d1073adf4a935f4a9e00f760f88cab4e"
result: "win"
pnl_usd: 31.239389
pnl_pct: 16.002146
exit_type: "TP"
exit_reason: "Take-profit hit (price 9.655e-05 >= target 9.310e-05)"
entry_time: "2026-11-29T13:15:46-05:00"
exit_time: "2026-11-29T13:16:58.847091-05:00"
entry_price: 7.8e-05
exit_price: 9e-05
usd_in: 195.22
hold_time: "1m 12s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 39043.3
peak_price: 9.7e-05
max_drawdown_pct: -1.871035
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
smart_wallet_count: 35
smart_wallets: ["0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x1cbc16ec16a02d7c91bc80219d6be34b8db588a5", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0x3b6745892645f13aa0610dc122c79d3eb5de9786", "0x47a63bcb60b6a6947d47eedc60208d36418d5f41", "0x5370a0db324e8abe9c28ff52437dafe3da43e956", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0xec1716d403f5e332848cd6579a5a3888fc732f78", "0xf392422365961dc583db9b740e467b87bac1ba22", "0x18b7074174eed20660c4e99db95a89e688a74382", "0xaa3dda45bc3a3deb4305c4329454da3adaee9c64", "0x48caea49c41d37671de2ce92d59ceee3e615b48b", "0xd17d2e870364658918e479174a0c4891d20053d1", "0xd27e43c1e2362d1d988c2f2dbe0e60094a15c4be", "0x7372bd7c6206d591cdf88671742f94a8ffb032af", "0x60374b8e52ed2fa9b143553320f40f4d30061ce5"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/tp"]
---
# R2-T13 ABR

Coin: [[ABR-5a869b61]]  ·  Exit: [[Exit TP]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +16.00% ($+31.2394)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +61.88% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] **PASS**: liq $39,043 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 82/32=2.56 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.749e-05->7.364e-05 (+9.1%, need -5%..+10%), liq $39,043->$41,161 (+5.4%, need >=-5%), 5m +76.65% (need +50..+150), buys/sells 86/35=2.46 (need >=2)
- [[Rule b]] **PASS**: score 15.45 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 35 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +711% 5m +61.88%, 1h buys/sells 82/32, vol1h/liq 1.32, score 15.45; smart wallets 35 (log only); pattern plan SL -10% TP +20% full sell, no trail, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_trial_v1); size $195.22 (1% of $39,043 liq = $390.43, cap 5% eq $524.65, 95% cash $9,968.28; binding: 1% liq; x0.5 young pool <1h (age 6m) from $390.43); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +61.88% (need +50..+150); F2 PASS vol1h/liq 1.32 (need >=0.82); F3 PASS liq $39,043 (need >=$30k); F4 PASS buys/sells 82/32=2.56 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.749e-05->7.364e-05 (+9.1%, need -5%..+10%), liq $39,043->$41,161 (+5.4%, need >=-5%), 5m +76.65% (need +50..+150), buys/sells 86/35=2.46 (need >=2)

## Exit
Take-profit hit (price 9.655e-05 >= target 9.310e-05)

## Mistake
None (win +16.0%, $+31.24): Take-profit hit (price 9.655e-05 >= target 9.310e-05). TP hit, peak +24.5%

## Lesson
What worked: entry score 15.45, liq $39,043; 5m +61.88% / 1h +711%; vol1h/liq 1.32; 1h buys/sells 82/32; held 1m 12s; TP hit, peak +24.5%. Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x40b2a8091f9ea5954e42137a2d7ab798d1073adf4a935f4a9e00f760f88cab4e
