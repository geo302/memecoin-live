---
trade: 69
run: 2
symbol: "NEAR"
name: "Near Protocol (NEAR)"
contract: "0xbE68a5d56fBb908999F1f0Af36488486A815d2c3"
pair: "0x168dcee6a04747c0d521abea76f621994eb40715d8bed204cba785fe7369c590"
result: "win"
pnl_usd: 25.824203
pnl_pct: 43.467771
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 5.085e-07; price 4.203e-07) | TP1 leg: sold 50% at 3.711e-07 for $45.51 (P&L $+15.80); total trade P&L $+25.82"
entry_time: "2026-12-14T03:58:19-05:00"
exit_time: "2026-12-14T03:59:23.167212-05:00"
entry_price: 0.0
exit_price: 0.0
usd_in: 59.41
hold_time: "1m 04s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 23760.84
peak_price: 1e-06
max_drawdown_pct: -17.347382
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
smart_wallets: ["0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0x47a63bcb60b6a6947d47eedc60208d36418d5f41", "0x7372bd7c6206d591cdf88671742f94a8ffb032af", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0x88182509a9d00770bc5f3f1d63c8b0ad66ce12a9", "0xe519220b2267f654631b011fde1992ff56feb237"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T69 NEAR

Coin: [[NEAR-be68d2c3]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +43.47% ($+25.8242)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +116% (need +50..+300), 1h +424% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] **PASS**: liq $23,761 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 54/20=2.70 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 3.483e-07->3.443e-07 (-1.1%, need -5%..+10%), liq $23,761->$23,590 (-0.7%, need >=-5%), 5m +113% (need +50..+300), buys/sells 56/21=2.67 (need >=2)
- [[Rule b]] **PASS**: score 15.55 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 23 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +424% 5m +116%, 1h buys/sells 54/20, vol1h/liq 1.15, score 15.55; smart wallets 23 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $118.81 (1% of $23,761 liq = $237.61, cap 5% eq $529.88, 95% cash $10,067.77; binding: 1% liq; x0.5 young pool <1h (age 6m) from $237.61); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +116% (need +50..+300), 1h +424% (need <= +3500); F2 PASS vol1h/liq 1.15 (need >=0.82); F3 PASS liq $23,761 (need >=$20k); F4 PASS buys/sells 54/20=2.70 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 3.483e-07->3.443e-07 (-1.1%, need -5%..+10%), liq $23,761->$23,590 (-0.7%, need >=-5%), 5m +113% (need +50..+300), buys/sells 56/21=2.67 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 5.085e-07; price 4.203e-07) | TP1 leg: sold 50% at 3.711e-07 for $45.51 (P&L $+15.80); total trade P&L $+25.82

## Mistake
None (win +43.5%, $+25.82): Trailing stop hit (runner 15% below peak 5.085e-07; price 4.203e-07) | TP1 leg: sold 50% at 3.711e-07 for $45.51 (P&L $+15.80); total trade P&L $+25.82. trail exit -17.3% from peak 5.085e-07 (peak +62.2% vs entry)

## Lesson
What worked: entry score 15.55, liq $23,761; 5m +116% / 1h +424%; vol1h/liq 1.15; 1h buys/sells 54/20; held 1m 04s; trail exit -17.3% from peak 5.085e-07 (peak +62.2% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x168dcee6a04747c0d521abea76f621994eb40715d8bed204cba785fe7369c590
