---
trade: 46
run: 2
symbol: "DRB"
name: "Grok has money"
contract: "0x4deA6dA1418C649626F0415A507A1b768F2920a0"
pair: "0xb747f70bffd21a69392b410b0419af4a8d0771c302d1747c9860b41f4823b2c3"
result: "loss"
pnl_usd: -23.819249
pnl_pct: -14.411453
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 5.348e-05 <= stop 5.765e-05)"
entry_time: "2026-12-10T05:02:23-05:00"
exit_time: "2026-12-10T05:02:34.955417-05:00"
entry_price: 6.2e-05
exit_price: 5.3e-05
usd_in: 165.28
hold_time: "0m 11s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 33055.95
peak_price: 6.4e-05
max_drawdown_pct: -16.925911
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
smart_wallet_count: 10
smart_wallets: ["0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x1bcc13aa3eb39ca5928c4e4cd1819c52705fe16e", "0xbb3c53b638df8c9d17dbe0beaa6f79f3780c0be9", "0xf9b527d5c003e86bb91b8b7f8b2ad40687860082"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T46 DRB

Coin: [[DRB-4dea20a0]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -14.41% ($-23.8192)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +222% (need +50..+300), 1h +662% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] **PASS**: liq $33,056 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 92/36=2.56 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.566e-05->6.007e-05 (+7.9%, need -5%..+10%), liq $33,056->$34,627 (+4.8%, need >=-5%), 5m +247% (need +50..+300), buys/sells 94/37=2.54 (need >=2)
- [[Rule b]] **PASS**: score 15.09 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 10 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +662% 5m +222%, 1h buys/sells 92/36, vol1h/liq 0.98, score 15.09; smart wallets 10 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $165.28 (1% of $33,056 liq = $330.56, cap 5% eq $531.62, 95% cash $9,953.63; binding: 1% liq; x0.5 young pool <1h (age 8m) from $330.56); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +222% (need +50..+300), 1h +662% (need <= +3500); F2 PASS vol1h/liq 0.98 (need >=0.82); F3 PASS liq $33,056 (need >=$20k); F4 PASS buys/sells 92/36=2.56 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 5.566e-05->6.007e-05 (+7.9%, need -5%..+10%), liq $33,056->$34,627 (+4.8%, need >=-5%), 5m +247% (need +50..+300), buys/sells 94/37=2.54 (need >=2)

## Exit
Stop-loss hit (price 5.348e-05 <= stop 5.765e-05)

## Mistake
Loss -14.4% ($-23.82): Stop-loss hit (price 5.348e-05 <= stop 5.765e-05). stop gap: market 5.348e-05 was 7.2% below the stop 5.765e-05; filled -14.4% vs planned -10%. Entry facts: entry score 15.09, liq $33,056; 5m +222% / 1h +662%; vol1h/liq 0.98; 1h buys/sells 92/36; held 0m 11s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xb747f70bffd21a69392b410b0419af4a8d0771c302d1747c9860b41f4823b2c3
