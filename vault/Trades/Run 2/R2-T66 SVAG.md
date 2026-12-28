---
trade: 66
run: 2
symbol: "SVAG"
name: "Sovereign Agent"
contract: "0x7c279609B5DbD1e3A82b1D6C6dCff880063fad2c"
pair: "0x9316d4e5709bef80f65ef3ab0096a8205050227443614b1f32fb815afa4223ec"
result: "win"
pnl_usd: 40.58212
pnl_pct: 37.891802
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 8.087e-05; price 6.442e-05) | TP1 leg: sold 50% at 7.132e-05 for $77.61 (P&L $+24.06); total trade P&L $+40.58"
entry_time: "2026-12-13T13:23:11-05:00"
exit_time: "2026-12-13T13:24:57.145421-05:00"
entry_price: 4.9e-05
exit_price: 6.4e-05
usd_in: 107.1
hold_time: "1m 46s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 21419.69
peak_price: 8.1e-05
max_drawdown_pct: -20.344266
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
smart_wallet_count: 21
smart_wallets: ["0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0xec1716d403f5e332848cd6579a5a3888fc732f78", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x3b6745892645f13aa0610dc122c79d3eb5de9786", "0x7372bd7c6206d591cdf88671742f94a8ffb032af"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: 9.93
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T66 SVAG

Coin: [[SVAG-7c27ad2c]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +37.89% ($+40.5821)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +89.3% (need +50..+300), 1h +1055% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] **PASS**: liq $21,420 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 89/27=3.30 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 9.9%, hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.267e-05->4.347e-05 (+1.9%, need -5%..+10%), liq $21,420->$21,655 (+1.1%, need >=-5%), 5m +92.85% (need +50..+300), buys/sells 90/29=3.10 (need >=2)
- [[Rule b]] **PASS**: score 16.86 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 21 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 9.9%, hp n/r]

## Why I entered
winner_pattern: 1h +1055% 5m +89.3%, 1h buys/sells 89/27, vol1h/liq 1.26, score 16.86; smart wallets 21 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $107.10 (1% of $21,420 liq = $214.20, cap 5% eq $525.86, 95% cash $9,991.30; binding: 1% liq; x0.5 young pool <1h (age 6m) from $214.20); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +89.3% (need +50..+300), 1h +1055% (need <= +3500); F2 PASS vol1h/liq 1.26 (need >=0.82); F3 PASS liq $21,420 (need >=$20k); F4 PASS buys/sells 89/27=3.30 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 9.9%, hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.267e-05->4.347e-05 (+1.9%, need -5%..+10%), liq $21,420->$21,655 (+1.1%, need >=-5%), 5m +92.85% (need +50..+300), buys/sells 90/29=3.10 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 8.087e-05; price 6.442e-05) | TP1 leg: sold 50% at 7.132e-05 for $77.61 (P&L $+24.06); total trade P&L $+40.58

## Mistake
None (win +37.9%, $+40.58): Trailing stop hit (runner 15% below peak 8.087e-05; price 6.442e-05) | TP1 leg: sold 50% at 7.132e-05 for $77.61 (P&L $+24.06); total trade P&L $+40.58. trail exit -20.3% from peak 8.087e-05 (peak +65.0% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #12 closed 21071 min earlier (TP win)

## Lesson
What worked: entry score 16.86, liq $21,420; 5m +89.3% / 1h +1055%; vol1h/liq 1.26; 1h buys/sells 89/27; held 1m 46s; trail exit -20.3% from peak 8.087e-05 (peak +65.0% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #12 closed 21071 min earlier (TP win). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x9316d4e5709bef80f65ef3ab0096a8205050227443614b1f32fb815afa4223ec
