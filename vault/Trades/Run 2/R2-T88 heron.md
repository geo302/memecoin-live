---
trade: 88
run: 2
symbol: "heron"
name: "blue heron"
contract: "0xb200000000000000000000771A4F76b5AaC3089d"
pair: "0x7b24a2946efcfae2e041bc007f050294f648954926052b9a817902596d7ca5ba"
result: "loss"
pnl_usd: -2.642657
pnl_pct: -2.693291
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 5.203e-05 <= stop 5.434e-05 = entry +2%, armed 14:40:37)"
entry_time: "2026-12-20T14:40:08-05:00"
exit_time: "2026-12-20T14:40:38.705896-05:00"
entry_price: 5.3e-05
exit_price: 5.2e-05
usd_in: 98.12
hold_time: "0m 30s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 39248.65
peak_price: 6e-05
max_drawdown_pct: -12.721123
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
smart_wallet_count: 47
smart_wallets: ["0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x216bb161c63c1a179b54d13ac323e9942c835300", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xec1716d403f5e332848cd6579a5a3888fc732f78", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0x47a63bcb60b6a6947d47eedc60208d36418d5f41", "0x7372bd7c6206d591cdf88671742f94a8ffb032af", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0xfceff75a34afaeef6a29110617a6e9b299d250bd", "0x3cbd6781a131cc61c5217193300c4fecc843fd45", "0xa1f1846cda17c561c96151e01896e49ce7270eec", "0xeb3755f142bc5faa04ce89461aad47e65f5f96fa", "0xbe6393e3021e52e6fa68025e52e3951539446bd2", "0x2f43fc4b96e78e077c6747f7e09a3401f5cb1948", "0x3b6745892645f13aa0610dc122c79d3eb5de9786", "0x5370a0db324e8abe9c28ff52437dafe3da43e956", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0x1cbc16ec16a02d7c91bc80219d6be34b8db588a5", "0x28dc17740585d46876e338bc1d3b14b3587b9926", "0x88182509a9d00770bc5f3f1d63c8b0ad66ce12a9", "0xf392422365961dc583db9b740e467b87bac1ba22", "0x48caea49c41d37671de2ce92d59ceee3e615b48b", "0xd17d2e870364658918e479174a0c4891d20053d1", "0xd27e43c1e2362d1d988c2f2dbe0e60094a15c4be", "0xbbb9469e7b1f047ed049f1609b18325084044111", "0x2e4d7706e208ce9a59a239886ca91ee0586db6a5", "0xc23ca1e9798532c1b1e3459b950f1c2a9c25ca80", "0xfba17b0bb3a2c01ae76278926d6f9787f72e7268", "0xea40703e3b8927d71a8ee5218531ee637820657e", "0x0160b1e04f5a023b7cedf4613813698cb0c34486"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/breakeven"]
---
# R2-T88 heron

Coin: [[heron-b200089d]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -2.69% ($-2.6427)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] **PASS**: liq $39,249 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 85/39=2.18 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.83e-05->4.933e-05 (+2.1%, need -5%..+10%), liq $39,249->$39,823 (+1.5%, need >=-5%), 5m +218% (need +50..+300), buys/sells 91/43=2.12 (need >=2)
- [[Rule b]] **PASS**: score 14.59 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 47 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +211% 5m +211%, 1h buys/sells 85/39, vol1h/liq 1.23, score 14.59; smart wallets 47 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $196.25 (1% of $39,249 liq = $392.49, cap 5% eq $529.51, 95% cash $10,060.62; binding: 1% liq; x0.5 young pool <1h (age 5m) from $392.49); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +211% (need +50..+300), 1h +211% (need <= +3500); F2 PASS vol1h/liq 1.23 (need >=0.82); F3 PASS liq $39,249 (need >=$20k); F4 PASS buys/sells 85/39=2.18 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.83e-05->4.933e-05 (+2.1%, need -5%..+10%), liq $39,249->$39,823 (+1.5%, need >=-5%), 5m +218% (need +50..+300), buys/sells 91/43=2.12 (need >=2)

## Exit
Breakeven stop hit (price 5.203e-05 <= stop 5.434e-05 = entry +2%, armed 14:40:37)

## Mistake
Loss -2.7% ($-2.64): Breakeven stop hit (price 5.203e-05 <= stop 5.434e-05 = entry +2%, armed 14:40:37). stop gap: market 5.203e-05 was 4.2% below the stop 5.434e-05; filled -2.7% vs planned -10%. Entry facts: entry score 14.59, liq $39,249; 5m +211% / 1h +211%; vol1h/liq 1.23; 1h buys/sells 85/39; held 0m 30s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x7b24a2946efcfae2e041bc007f050294f648954926052b9a817902596d7ca5ba
