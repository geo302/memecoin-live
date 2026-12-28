---
trade: 47
run: 2
symbol: "Nupu"
name: "Nupu"
contract: "0x411ce4170c6BECFBD131CD0323dbEDF21A4bc4D2"
pair: "0xd4f5c3ffba14639f3e4ad0df5297cfeb399d8742ace6373ab48e5b4c779c0dd2"
result: "win"
pnl_usd: 134.565095
pnl_pct: 78.203693
exit_type: "TP"
exit_reason: "Take-profit hit (runner hard TP: price 1.333e-04 >= target 1.224e-04 = +100%) | TP1 leg: sold 50% at 8.606e-05 for $120.35 (P&L $+34.32); total trade P&L $+134.57"
entry_time: "2026-12-10T06:50:55-05:00"
exit_time: "2026-12-10T07:02:25.738644-05:00"
entry_price: 6.1e-05
exit_price: 0.000133
usd_in: 172.07
hold_time: "11m 30s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 34415.0
peak_price: 0.000133
max_drawdown_pct: -10.015781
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
smart_wallet_count: 25
smart_wallets: ["0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x7372bd7c6206d591cdf88671742f94a8ffb032af", "0x60374b8e52ed2fa9b143553320f40f4d30061ce5", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0x3cbd6781a131cc61c5217193300c4fecc843fd45", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x1cbc16ec16a02d7c91bc80219d6be34b8db588a5", "0xa1f1846cda17c561c96151e01896e49ce7270eec"]
f7_gp_buy_tax_pct: 0.0
f7_gp_sell_tax_pct: 0.0
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: 0.0
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/tp"]
---
# R2-T47 Nupu

Coin: [[Nupu-411cc4d2]]  ·  Exit: [[Exit TP]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +78.20% ($+134.5651)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +57.97% (need +50..+300), 1h +706% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] **PASS**: liq $34,415 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 66/18=3.67 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.928e-05->6.126e-05 (+3.3%, need -5%..+10%), liq $34,415->$35,113 (+2.0%, need >=-5%), 5m +63.24% (need +50..+300), buys/sells 67/18=3.72 (need >=2)
- [[Rule b]] **PASS**: score 17.19 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 25 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## Why I entered
winner_pattern: 1h +706% 5m +57.97%, 1h buys/sells 66/18, vol1h/liq 0.86, score 17.19; smart wallets 25 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $172.07 (1% of $34,415 liq = $344.15, cap 5% eq $530.42, 95% cash $9,931.00; binding: 1% liq; x0.5 young pool <1h (age 11m) from $344.15); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +57.97% (need +50..+300), 1h +706% (need <= +3500); F2 PASS vol1h/liq 0.86 (need >=0.82); F3 PASS liq $34,415 (need >=$20k); F4 PASS buys/sells 66/18=3.67 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.928e-05->6.126e-05 (+3.3%, need -5%..+10%), liq $34,415->$35,113 (+2.0%, need >=-5%), 5m +63.24% (need +50..+300), buys/sells 67/18=3.72 (need >=2)

## Exit
Take-profit hit (runner hard TP: price 1.333e-04 >= target 1.224e-04 = +100%) | TP1 leg: sold 50% at 8.606e-05 for $120.35 (P&L $+34.32); total trade P&L $+134.57

## Mistake
None (win +78.2%, $+134.57): Take-profit hit (runner hard TP: price 1.333e-04 >= target 1.224e-04 = +100%) | TP1 leg: sold 50% at 8.606e-05 for $120.35 (P&L $+34.32); total trade P&L $+134.57. TP filled at market +117.8% vs +25% target (price jumped between checks)

## Lesson
What worked: entry score 17.19, liq $34,415; 5m +57.97% / 1h +706%; vol1h/liq 0.86; 1h buys/sells 66/18; held 11m 30s; TP filled at market +117.8% vs +25% target (price jumped between checks). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xd4f5c3ffba14639f3e4ad0df5297cfeb399d8742ace6373ab48e5b4c779c0dd2
