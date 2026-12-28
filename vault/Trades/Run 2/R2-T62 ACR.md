---
trade: 62
run: 2
symbol: "ACR"
name: "ACR🔥"
contract: "0xCecdd5b1D7b4D1C35Dfe19C9631BbbE78112CB94"
pair: "0x9c379d26317abde85b1e6bf7867871b5f3ba7b22e76c31010895fbcb0e17639a"
result: "win"
pnl_usd: 117.805571
pnl_pct: 69.489513
exit_type: "TP"
exit_reason: "Take-profit hit (runner hard TP: price 1.137e-04 >= target 1.039e-04 = +100%) | TP1 leg: sold 50% at 6.334e-05 for $102.88 (P&L $+18.11); total trade P&L $+117.81"
entry_time: "2026-12-13T04:13:44-05:00"
exit_time: "2026-12-13T04:18:50.661266-05:00"
entry_price: 5.2e-05
exit_price: 0.000113
usd_in: 169.53
hold_time: "5m 06s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 33907.1
peak_price: 0.000114
max_drawdown_pct: -11.152745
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
smart_wallet_count: 31
smart_wallets: ["0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x47a63bcb60b6a6947d47eedc60208d36418d5f41", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x7372bd7c6206d591cdf88671742f94a8ffb032af", "0x60374b8e52ed2fa9b143553320f40f4d30061ce5", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0xfceff75a34afaeef6a29110617a6e9b299d250bd", "0x3cbd6781a131cc61c5217193300c4fecc843fd45", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x5370a0db324e8abe9c28ff52437dafe3da43e956", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0x88182509a9d00770bc5f3f1d63c8b0ad66ce12a9", "0xa1f1846cda17c561c96151e01896e49ce7270eec"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/tp"]
---
# R2-T62 ACR

Coin: [[ACR-cecdcb94]]  ·  Exit: [[Exit TP]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +69.49% ($+117.8056)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +230% (need +50..+300), 1h +821% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] **PASS**: liq $33,907 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 78/22=3.55 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.158e-05->6.107e-05 (-0.8%, need -5%..+10%), liq $33,907->$33,735 (-0.5%, need >=-5%), 5m +227% (need +50..+300), buys/sells 81/26=3.12 (need >=2)
- [[Rule b]] **PASS**: score 17.0 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 31 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +821% 5m +230%, 1h buys/sells 78/22, vol1h/liq 0.91, score 17.0; smart wallets 31 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $169.53 (1% of $33,907 liq = $339.07, cap 5% eq $535.26, 95% cash $10,169.94; binding: 1% liq; x0.5 young pool <1h (age 5m) from $339.07); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +230% (need +50..+300), 1h +821% (need <= +3500); F2 PASS vol1h/liq 0.91 (need >=0.82); F3 PASS liq $33,907 (need >=$20k); F4 PASS buys/sells 78/22=3.55 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.158e-05->6.107e-05 (-0.8%, need -5%..+10%), liq $33,907->$33,735 (-0.5%, need >=-5%), 5m +227% (need +50..+300), buys/sells 81/26=3.12 (need >=2)

## Exit
Take-profit hit (runner hard TP: price 1.137e-04 >= target 1.039e-04 = +100%) | TP1 leg: sold 50% at 6.334e-05 for $102.88 (P&L $+18.11); total trade P&L $+117.81

## Mistake
None (win +69.5%, $+117.81): Take-profit hit (runner hard TP: price 1.137e-04 >= target 1.039e-04 = +100%) | TP1 leg: sold 50% at 6.334e-05 for $102.88 (P&L $+18.11); total trade P&L $+117.81. TP filled at market +119.0% vs +25% target (price jumped between checks); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #40 closed 8353 min earlier (loss)

## Lesson
What worked: entry score 17.0, liq $33,907; 5m +230% / 1h +821%; vol1h/liq 0.91; 1h buys/sells 78/22; held 5m 06s; TP filled at market +119.0% vs +25% target (price jumped between checks); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #40 closed 8353 min earlier (loss). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x9c379d26317abde85b1e6bf7867871b5f3ba7b22e76c31010895fbcb0e17639a
