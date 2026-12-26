---
trade: 73
run: 2
symbol: "PRED"
name: "Predock"
contract: "0x2805310754EF3dD30F9C858247992371489951F3"
pair: "0x975b2c99fc417bbf817a6be98dc0f20dd83adcbfaf99c9912f3ae302d95a9921"
result: "loss"
pnl_usd: -23.940429
pnl_pct: -13.639716
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 7.191e-05 <= stop 7.688e-05)"
entry_time: "2026-12-15T10:35:56-05:00"
exit_time: "2026-12-15T10:35:59.060607-05:00"
entry_price: 8.3e-05
exit_price: 7.1e-05
usd_in: 175.52
hold_time: "0m 03s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 35104.49
peak_price: 8.3e-05
max_drawdown_pct: -13.009917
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
smart_wallets: ["0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0x3cbd6781a131cc61c5217193300c4fecc843fd45"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T73 PRED

Coin: [[PRED-280551f3]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -13.64% ($-23.9404)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +211% (need +50..+300), 1h +1005% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] **PASS**: liq $35,104 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 112/55=2.04 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.877e-05->7.373e-05 (+7.2%, need -5%..+10%), liq $35,104->$36,568 (+4.2%, need >=-5%), 5m +233% (need +50..+300), buys/sells 121/59=2.05 (need >=2)
- [[Rule b]] **PASS**: score 14.31 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 19 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1005% 5m +211%, 1h buys/sells 112/55, vol1h/liq 1.24, score 14.31; smart wallets 19 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $175.52 (1% of $35,104 liq = $351.04, cap 5% eq $533.02, 95% cash $10,127.33; binding: 1% liq; x0.5 young pool <1h (age 6m) from $351.04); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +211% (need +50..+300), 1h +1005% (need <= +3500); F2 PASS vol1h/liq 1.24 (need >=0.82); F3 PASS liq $35,104 (need >=$20k); F4 PASS buys/sells 112/55=2.04 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.877e-05->7.373e-05 (+7.2%, need -5%..+10%), liq $35,104->$36,568 (+4.2%, need >=-5%), 5m +233% (need +50..+300), buys/sells 121/59=2.05 (need >=2)

## Exit
Stop-loss hit (price 7.191e-05 <= stop 7.688e-05)

## Mistake
Loss -13.6% ($-23.94): Stop-loss hit (price 7.191e-05 <= stop 7.688e-05). stop gap: market 7.191e-05 was 6.5% below the stop 7.688e-05; filled -13.6% vs planned -10%. Entry facts: entry score 14.31, liq $35,104; 5m +211% / 1h +1005%; vol1h/liq 1.24; 1h buys/sells 112/55; held 0m 03s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x975b2c99fc417bbf817a6be98dc0f20dd83adcbfaf99c9912f3ae302d95a9921
