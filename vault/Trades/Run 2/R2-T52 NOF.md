---
trade: 52
run: 2
symbol: "NOF"
name: "National Oil Fund"
contract: "0xdFa3FB0b3A933EA8e5c26f10CF7EaE50Db9833bB"
pair: "0xd4e8b48d026b994e02177e5efffdfd76eaf0727b6ba37f32f685d4a3815a5f95"
result: "win"
pnl_usd: 24.832362
pnl_pct: 20.932616
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 5.832e-07; price 3.758e-07) | TP1 leg: sold 50% at 3.563e-07 for $69.83 (P&L $+10.51); total trade P&L $+24.83"
entry_time: "2026-12-11T02:35:07-05:00"
exit_time: "2026-12-11T02:38:37.058689-05:00"
entry_price: 0.0
exit_price: 0.0
usd_in: 118.63
hold_time: "3m 30s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 23725.96
peak_price: 1e-06
max_drawdown_pct: -35.551023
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
smart_wallet_count: 19
smart_wallets: ["0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x60374b8e52ed2fa9b143553320f40f4d30061ce5", "0xfceff75a34afaeef6a29110617a6e9b299d250bd"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T52 NOF

Coin: [[NOF-dfa333bb]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +20.93% ($+24.8324)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +273% (need +50..+300), 1h +338% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] **PASS**: liq $23,726 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 51/19=2.68 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.179e-07->3.329e-07 (+4.7%, need -5%..+10%), liq $23,726->$23,797 (+0.3%, need >=-5%), 5m +290% (need +50..+300), buys/sells 55/20=2.75 (need >=2)
- [[Rule b]] **PASS**: score 15.46 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 19 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +338% 5m +273%, 1h buys/sells 51/19, vol1h/liq 1.09, score 15.46; smart wallets 19 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $118.63 (1% of $23,726 liq = $237.26, cap 5% eq $535.30, 95% cash $10,170.72; binding: 1% liq; x0.5 young pool <1h (age 6m) from $237.26); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +273% (need +50..+300), 1h +338% (need <= +3500); F2 PASS vol1h/liq 1.09 (need >=0.82); F3 PASS liq $23,726 (need >=$20k); F4 PASS buys/sells 51/19=2.68 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.179e-07->3.329e-07 (+4.7%, need -5%..+10%), liq $23,726->$23,797 (+0.3%, need >=-5%), 5m +290% (need +50..+300), buys/sells 55/20=2.75 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 5.832e-07; price 3.758e-07) | TP1 leg: sold 50% at 3.563e-07 for $69.83 (P&L $+10.51); total trade P&L $+24.83

## Mistake
None (win +20.9%, $+24.83): Trailing stop hit (runner 15% below peak 5.832e-07; price 3.758e-07) | TP1 leg: sold 50% at 3.563e-07 for $69.83 (P&L $+10.51); total trade P&L $+24.83. trail exit -35.6% from peak 5.832e-07 (peak +93.5% vs entry)

## Lesson
What worked: entry score 15.46, liq $23,726; 5m +273% / 1h +338%; vol1h/liq 1.09; 1h buys/sells 51/19; held 3m 30s; trail exit -35.6% from peak 5.832e-07 (peak +93.5% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xd4e8b48d026b994e02177e5efffdfd76eaf0727b6ba37f32f685d4a3815a5f95
