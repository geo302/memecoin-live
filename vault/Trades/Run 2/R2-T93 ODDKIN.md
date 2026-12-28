---
trade: 93
run: 2
symbol: "ODDKIN"
name: "Oddkin"
contract: "0xca815b6fb549290a446eeC3ee25801B93415078F"
pair: "0x00f91315825805f862520fdb32c13df584e980033890f750962a5def45557ff0"
result: "win"
pnl_usd: 48.550121
pnl_pct: 18.412516
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.409e-04; price 1.163e-04) | TP1 leg: sold 50% at 1.259e-04 for $162.30 (P&L $+30.46); total trade P&L $+48.55"
entry_time: "2026-12-21T10:38:41-05:00"
exit_time: "2026-12-21T10:40:22.761199-05:00"
entry_price: 0.000102
exit_price: 0.000116
usd_in: 263.68
hold_time: "1m 41s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 68021.36
peak_price: 0.000141
max_drawdown_pct: -17.416244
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
smart_wallets: ["0x7c4541193a4928d14eb37e645adee082bce84ab9", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0x47a63bcb60b6a6947d47eedc60208d36418d5f41", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x60374b8e52ed2fa9b143553320f40f4d30061ce5", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0xfceff75a34afaeef6a29110617a6e9b299d250bd", "0x88182509a9d00770bc5f3f1d63c8b0ad66ce12a9", "0xa1f1846cda17c561c96151e01896e49ce7270eec", "0xe519220b2267f654631b011fde1992ff56feb237", "0x802dec14a6356badb9ef22a5ba2c43b552527e33", "0xeb3755f142bc5faa04ce89461aad47e65f5f96fa", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x6f96fbef876db3aa7b41b6e3a8c1cd259d0607a5", "0x28dc17740585d46876e338bc1d3b14b3587b9926", "0xbbb9469e7b1f047ed049f1609b18325084044111", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0xba3ac3468a8dafcaafd321922adbc86237024756"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T93 ODDKIN

Coin: [[ODDKIN-ca81078f]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +18.41% ($+48.5501)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +153% (need +50..+300), 1h +684% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.55 (need >=0.82)
- [[Rule F3]] **PASS**: liq $68,021 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 176/86=2.05 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001159->0.0001225 (+5.7%, need -5%..+10%), liq $68,021->$70,357 (+3.4%, need >=-5%), 5m +55.32% (need +50..+300), buys/sells 179/87=2.06 (need >=2)
- [[Rule b]] **PASS**: score 14.65 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 35 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +684% 5m +153%, 1h buys/sells 176/86, vol1h/liq 1.55, score 14.65; smart wallets 35 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $263.68 (1% of $68,021 liq = $680.21, cap 5% eq $527.36, 95% cash $10,019.93; binding: cap 5% eq; x0.5 young pool <1h (age 9m) from $527.36); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +153% (need +50..+300), 1h +684% (need <= +3500); F2 PASS vol1h/liq 1.55 (need >=0.82); F3 PASS liq $68,021 (need >=$20k); F4 PASS buys/sells 176/86=2.05 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001159->0.0001225 (+5.7%, need -5%..+10%), liq $68,021->$70,357 (+3.4%, need >=-5%), 5m +55.32% (need +50..+300), buys/sells 179/87=2.06 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.409e-04; price 1.163e-04) | TP1 leg: sold 50% at 1.259e-04 for $162.30 (P&L $+30.46); total trade P&L $+48.55

## Mistake
None (win +18.4%, $+48.55): Trailing stop hit (runner 15% below peak 1.409e-04; price 1.163e-04) | TP1 leg: sold 50% at 1.259e-04 for $162.30 (P&L $+30.46); total trade P&L $+48.55. trail exit -17.4% from peak 0.0001409 (peak +38.2% vs entry)

## Lesson
What worked: entry score 14.65, liq $68,021; 5m +153% / 1h +684%; vol1h/liq 1.55; 1h buys/sells 176/86; held 1m 41s; trail exit -17.4% from peak 0.0001409 (peak +38.2% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x00f91315825805f862520fdb32c13df584e980033890f750962a5def45557ff0
