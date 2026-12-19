---
trade: 53
run: 2
symbol: "NOF"
name: "National Oil Fund"
contract: "0xdFa3FB0b3A933EA8e5c26f10CF7EaE50Db9833bB"
pair: "0xd4e8b48d026b994e02177e5efffdfd76eaf0727b6ba37f32f685d4a3815a5f95"
result: "loss"
pnl_usd: -24.786885
pnl_pct: -13.07532
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 4.025e-07 <= stop 4.261e-07)"
entry_time: "2026-12-11T02:41:40-05:00"
exit_time: "2026-12-11T02:42:05.513726-05:00"
entry_price: 0.0
exit_price: 0.0
usd_in: 189.57
hold_time: "0m 25s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 37914.12
peak_price: 0.0
max_drawdown_pct: -14.409484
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
smart_wallet_count: 44
smart_wallets: ["0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x60374b8e52ed2fa9b143553320f40f4d30061ce5", "0xfceff75a34afaeef6a29110617a6e9b299d250bd", "0x3cbd6781a131cc61c5217193300c4fecc843fd45", "0x88182509a9d00770bc5f3f1d63c8b0ad66ce12a9", "0xa1f1846cda17c561c96151e01896e49ce7270eec", "0xe519220b2267f654631b011fde1992ff56feb237", "0xeb3755f142bc5faa04ce89461aad47e65f5f96fa", "0xbe6393e3021e52e6fa68025e52e3951539446bd2", "0x2f43fc4b96e78e077c6747f7e09a3401f5cb1948", "0x188e411e3c1a63e6041b9391d292156da0a1b60f", "0x28dc17740585d46876e338bc1d3b14b3587b9926", "0xbbb9469e7b1f047ed049f1609b18325084044111", "0x0160b1e04f5a023b7cedf4613813698cb0c34486", "0x57ed1c19a290f0588dd19afac340ed27c0ffa856", "0x346c7bf865ace9af7bfd7ac841793d7e6b3e0030", "0x8ef66fd6ea792a789c8cd31b1579c64f8b59d915", "0x7f6f3a80aedd220cc8a1b4eb7e7535c797343393", "0xaf734b11a5e2c0016df63ee4d7ae031dd4488c4d", "0x60d55d28b11c505fbdb26f07d11abc161269f8b6", "0x1c14750ba7f434226d11548269c28eafa2078eae", "0x906fb782a6669c70f5efbf32005c03cc65f43b0c", "0x427cc4de2b3d8e4970e1ae2c98ae15a382b438fe", "0x190d59028b9d2e73570bdc226dab3153e29869ee", "0xb2553b1866bc64304cec7dcc1d383f8bd9b3e586", "0x283d0d2b354fe844974727d04047abffc846bd8b", "0x67cc1f0e41a0a11c47db379b81624feb92829ad0", "0x1a87e6f6b26902b2b2940ba4a365fc3871372ff1"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T53 NOF

Coin: [[NOF-dfa333bb]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -13.08% ($-24.7869)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +90.08% (need +50..+300), 1h +852% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.27 (need >=0.82)
- [[Rule F3]] **PASS**: liq $37,914 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 104/48=2.17 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.906e-07->7.178e-07 (+3.9%, need -5%..+10%), liq $37,914->$38,292 (+1.0%, need >=-5%), 5m +75.19% (need +50..+300), buys/sells 108/50=2.16 (need >=2)
- [[Rule b]] **PASS**: score 14.6 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 44 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +852% 5m +90.08%, 1h buys/sells 104/48, vol1h/liq 1.27, score 14.6; smart wallets 44 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $189.57 (1% of $37,914 liq = $379.14, cap 5% eq $536.54, 95% cash $10,194.31; binding: 1% liq; x0.5 young pool <1h (age 12m) from $379.14); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +90.08% (need +50..+300), 1h +852% (need <= +3500); F2 PASS vol1h/liq 1.27 (need >=0.82); F3 PASS liq $37,914 (need >=$20k); F4 PASS buys/sells 104/48=2.17 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.906e-07->7.178e-07 (+3.9%, need -5%..+10%), liq $37,914->$38,292 (+1.0%, need >=-5%), 5m +75.19% (need +50..+300), buys/sells 108/50=2.16 (need >=2)

## Exit
Stop-loss hit (price 4.025e-07 <= stop 4.261e-07)

## Mistake
Loss -13.1% ($-24.79): Stop-loss hit (price 4.025e-07 <= stop 4.261e-07). stop gap: market 4.025e-07 was 5.5% below the stop 4.261e-07; filled -13.1% vs planned -10%; re-entry: same contract as #52 closed 3 min earlier (win). Entry facts: entry score 14.6, liq $37,914; 5m +90.08% / 1h +852%; vol1h/liq 1.27; 1h buys/sells 104/48; held 0m 25s.

## Lesson
ticker had been traded before; watch repeated tickers (copycat contracts) for a pattern; stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xd4e8b48d026b994e02177e5efffdfd76eaf0727b6ba37f32f685d4a3815a5f95
