---
trade: 68
run: 2
symbol: "Opportunity"
name: "You just need to look for it."
contract: "0xd544353760Bdd42B38012359f4f5bfA9a1589d94"
pair: "0x893d66d0c437d28511fe9487e8b8413a055b8ed811833fcf72f9681a4e13ed25"
result: "loss"
pnl_usd: -20.395028
pnl_pct: -11.55133
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 7.746e-05 <= stop 8.075e-05)"
entry_time: "2026-12-13T18:29:18-05:00"
exit_time: "2026-12-13T18:29:26.094370-05:00"
entry_price: 8.7e-05
exit_price: 7.7e-05
usd_in: 176.56
hold_time: "0m 08s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 35313.03
peak_price: 9e-05
max_drawdown_pct: -14.067715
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
smart_wallet_count: 37
smart_wallets: ["0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x47a63bcb60b6a6947d47eedc60208d36418d5f41", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x7372bd7c6206d591cdf88671742f94a8ffb032af", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0xfceff75a34afaeef6a29110617a6e9b299d250bd", "0x88182509a9d00770bc5f3f1d63c8b0ad66ce12a9", "0xa1f1846cda17c561c96151e01896e49ce7270eec", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0xe519220b2267f654631b011fde1992ff56feb237", "0x802dec14a6356badb9ef22a5ba2c43b552527e33", "0xeb3755f142bc5faa04ce89461aad47e65f5f96fa", "0x6f96fbef876db3aa7b41b6e3a8c1cd259d0607a5", "0x28dc17740585d46876e338bc1d3b14b3587b9926", "0xbbb9469e7b1f047ed049f1609b18325084044111", "0x0160b1e04f5a023b7cedf4613813698cb0c34486", "0x57ed1c19a290f0588dd19afac340ed27c0ffa856", "0x582d011152e93f470a937a72e5f846f76d43db1d", "0x25e460bc1abe2bb7a09973574c26ca231f2b7c4f"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T68 Opportunity

Coin: [[Opportunity-d5449d94]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -11.55% ($-20.3950)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +241% (need +50..+300), 1h +1438% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] **PASS**: liq $35,313 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 94/39=2.41 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.937e-05->8.057e-05 (+1.5%, need -5%..+10%), liq $35,313->$35,617 (+0.9%, need >=-5%), 5m +144% (need +50..+300), buys/sells 97/41=2.37 (need >=2)
- [[Rule b]] **PASS**: score 14.97 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 37 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1438% 5m +241%, 1h buys/sells 94/39, vol1h/liq 1.15, score 14.97; smart wallets 37 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $176.56 (1% of $35,313 liq = $353.13, cap 5% eq $530.90, 95% cash $10,087.15; binding: 1% liq; x0.5 young pool <1h (age 9m) from $353.13); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +241% (need +50..+300), 1h +1438% (need <= +3500); F2 PASS vol1h/liq 1.15 (need >=0.82); F3 PASS liq $35,313 (need >=$20k); F4 PASS buys/sells 94/39=2.41 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.937e-05->8.057e-05 (+1.5%, need -5%..+10%), liq $35,313->$35,617 (+0.9%, need >=-5%), 5m +144% (need +50..+300), buys/sells 97/41=2.37 (need >=2)

## Exit
Stop-loss hit (price 7.746e-05 <= stop 8.075e-05)

## Mistake
Loss -11.6% ($-20.40): Stop-loss hit (price 7.746e-05 <= stop 8.075e-05). stop gap: market 7.746e-05 was 4.1% below the stop 8.075e-05; filled -11.6% vs planned -10%. Entry facts: entry score 14.97, liq $35,313; 5m +241% / 1h +1438%; vol1h/liq 1.15; 1h buys/sells 94/39; held 0m 08s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x893d66d0c437d28511fe9487e8b8413a055b8ed811833fcf72f9681a4e13ed25
