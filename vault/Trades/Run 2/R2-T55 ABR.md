---
trade: 55
run: 2
symbol: "ABR"
name: "American Bitcoin Reserve"
contract: "0xAe5DC5ddA20cae103cD161CD191496E446A3FBFF"
pair: "0x2a4ac319a8c84fac2860231781ef62c6300ee5ea942898b36d27ae16e6e2a5a1"
result: "loss"
pnl_usd: -38.620975
pnl_pct: -26.962423
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 4.514e-05 <= stop 6.249e-05 = entry +2%, armed 09:38:55)"
entry_time: "2026-12-11T09:37:46-05:00"
exit_time: "2026-12-11T09:39:22.168244-05:00"
entry_price: 6.1e-05
exit_price: 4.5e-05
usd_in: 143.24
hold_time: "1m 36s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 28647.66
peak_price: 7.2e-05
max_drawdown_pct: -37.506734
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
smart_wallet_count: 50
smart_wallets: ["0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x2d727563704957eedb2eeb945a54f42de6d06921", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x0685186cb7fd822fe8d48945e24c876b620a2b18", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082", "0x7372bd7c6206d591cdf88671742f94a8ffb032af", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x3cbd6781a131cc61c5217193300c4fecc843fd45", "0xe519220b2267f654631b011fde1992ff56feb237", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0xfceff75a34afaeef6a29110617a6e9b299d250bd", "0x88182509a9d00770bc5f3f1d63c8b0ad66ce12a9", "0xa1f1846cda17c561c96151e01896e49ce7270eec", "0x802dec14a6356badb9ef22a5ba2c43b552527e33", "0xeb3755f142bc5faa04ce89461aad47e65f5f96fa", "0xbe6393e3021e52e6fa68025e52e3951539446bd2", "0x2f43fc4b96e78e077c6747f7e09a3401f5cb1948", "0x28dc17740585d46876e338bc1d3b14b3587b9926", "0x2e4d7706e208ce9a59a239886ca91ee0586db6a5", "0x0160b1e04f5a023b7cedf4613813698cb0c34486", "0x57ed1c19a290f0588dd19afac340ed27c0ffa856", "0x582d011152e93f470a937a72e5f846f76d43db1d", "0x346c7bf865ace9af7bfd7ac841793d7e6b3e0030", "0x8ef66fd6ea792a789c8cd31b1579c64f8b59d915", "0x25e460bc1abe2bb7a09973574c26ca231f2b7c4f", "0xaf734b11a5e2c0016df63ee4d7ae031dd4488c4d", "0x99ced75f26139f115ed4e8537febb371eaa6ea72", "0x60d55d28b11c505fbdb26f07d11abc161269f8b6", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x1c14750ba7f434226d11548269c28eafa2078eae", "0x906fb782a6669c70f5efbf32005c03cc65f43b0c", "0x427cc4de2b3d8e4970e1ae2c98ae15a382b438fe", "0x799e68ecb6f7cad63fc9bc532492979a33b82c36", "0x03bd8afc040d1eafbc92d21d122bbf6e0d687fdd", "0x283d0d2b354fe844974727d04047abffc846bd8b", "0x3a7ba9504495dd463d074b31522fddbdb1bd352f", "0x82c8201a3ca556f5f91537ff4cc05f9422c62f52", "0x184f1a7ce5bdaef6dbd125ea7ad44e4e606ac5ca", "0xac28113fb5c8caddb023179f6114845fc7548875"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/breakeven"]
---
# R2-T55 ABR

Coin: [[ABR-ae5dfbff]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -26.96% ($-38.6210)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +131% (need +50..+300), 1h +990% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.73 (need >=0.82)
- [[Rule F3]] **PASS**: liq $28,648 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 95/43=2.21 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.51e-05->5.712e-05 (+3.7%, need -5%..+10%), liq $28,648->$29,367 (+2.5%, need >=-5%), 5m +140% (need +50..+300), buys/sells 96/43=2.23 (need >=2)
- [[Rule b]] **PASS**: score 15.15 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 50 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +990% 5m +131%, 1h buys/sells 95/43, vol1h/liq 1.73, score 15.15; smart wallets 50 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $143.24 (1% of $28,648 liq = $286.48, cap 5% eq $534.27, 95% cash $10,151.19; binding: 1% liq; x0.5 young pool <1h (age 11m) from $286.48); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +131% (need +50..+300), 1h +990% (need <= +3500); F2 PASS vol1h/liq 1.73 (need >=0.82); F3 PASS liq $28,648 (need >=$20k); F4 PASS buys/sells 95/43=2.21 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.51e-05->5.712e-05 (+3.7%, need -5%..+10%), liq $28,648->$29,367 (+2.5%, need >=-5%), 5m +140% (need +50..+300), buys/sells 96/43=2.23 (need >=2)

## Exit
Breakeven stop hit (price 4.514e-05 <= stop 6.249e-05 = entry +2%, armed 09:38:55)

## Mistake
Loss -27.0% ($-38.62): Breakeven stop hit (price 4.514e-05 <= stop 6.249e-05 = entry +2%, armed 09:38:55). stop gap: market 4.514e-05 was 27.8% below the stop 6.249e-05; filled -27.0% vs planned -10%; re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #51 closed 749 min earlier (win); gave back a +17.9% peak and closed at a loss. Entry facts: entry score 15.15, liq $28,648; 5m +131% / 1h +990%; vol1h/liq 1.73; 1h buys/sells 95/43; held 1m 36s.

## Lesson
ticker had been traded before; watch repeated tickers (copycat contracts) for a pattern; stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap; trail armed at +15% with an 8% width still lost money; consider a breakeven stop once +15% is reached.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Trailing stops]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x2a4ac319a8c84fac2860231781ef62c6300ee5ea942898b36d27ae16e6e2a5a1
