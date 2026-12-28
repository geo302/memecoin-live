---
trade: 95
run: 2
symbol: "BASEDUCK"
name: "Baseduck"
contract: "0xb2000000000000000000001F55f88CFC0bcaa464"
pair: "0xd122f47a4304e02a0d6172845584b2988d45f0d49777684ef3f31ae637407336"
result: "win"
pnl_usd: 18.474219
pnl_pct: 20.290191
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 8.013e-05; price 6.514e-05) | TP1 leg: sold 50% at 7.293e-05 for $57.86 (P&L $+12.33); total trade P&L $+18.47"
entry_time: "2026-12-21T12:17:01-05:00"
exit_time: "2026-12-21T12:19:01.970637-05:00"
entry_price: 5.7e-05
exit_price: 6.5e-05
usd_in: 91.05
hold_time: "2m 00s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 36418.0
peak_price: 8e-05
max_drawdown_pct: -18.708471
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
smart_wallet_count: 22
smart_wallets: ["0xb003133b6065c1aa80270a7c3874cffea42e3ad1", "0x9323515e6a6db14ef0631c1db8ffd8f1779f6a2c", "0x9f7dbc5de4c155414091d53d2ceb16ff5d43e9a5", "0xb7ab79dee34faf1860095e08ff6bb4de82155f9e", "0xc38b81fc8920eed587465f38ebb26d6b6d518c73", "0x8def5c158f95abb65f1594f3a7e4d7c4ed744475", "0x75a6140c94b2d587e0483b83255e099766c7fa46", "0xb2ce94fb0a058a886547f153810c89b6867b1d3b", "0xc4fc9bc1576c82fe94909b758da70cd005a014e9", "0xda9f5ee6bfe7a59b0eebbecbde52496d2382b56c", "0x26c07bcb213288f4229b097f8701a92d8f06ec8a", "0x6ea656ef48ccf08b3794890b7430584baa6778c2", "0x99c94e6c36a73103bc101802769b40e091e127ad", "0xafca502bd4fe8c7fdd2a9a742c9aff5c5133c516", "0xc3ade44fdf0c04b8f1aec9554344d30ec2dbaf07", "0x8b8dc1286a02dbc455e4ff7835f9470c889ef16a", "0x2f460bf5567bb0bcc4aad312eb6bdcb07bfd88b5", "0x5f1dffa6b22f867a47a5d4d497abbce6ca29a362", "0x78b5f9439f1421c41219a92d785ddf8a2b9fd95e", "0x0feb75095c3ca3f7a184d491c74dbec362104db6", "0x09ba02f5c4cc1cb8f5f9d9f9ff480f22354c2ad2", "0x3ab4e13e8c0a5fe59b2ea240d9474ad3a2eaa1e0"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T95 BASEDUCK

Coin: [[BASEDUCK-b200a464]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +20.29% ($+18.4742)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +75.18% (need +50..+300), 1h +341% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.48 (need >=0.82)
- [[Rule F3]] **PASS**: liq $36,418 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 107/45=2.38 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.91e-05->5.31e-05 (+8.1%, need -5%..+10%), liq $36,418->$37,457 (+2.9%, need >=-5%), 5m +89.44% (need +50..+300), buys/sells 109/45=2.42 (need >=2)
- [[Rule b]] **PASS**: score 15.24 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 22 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +341% 5m +75.18%, 1h buys/sells 107/45, vol1h/liq 1.48, score 15.24; smart wallets 22 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $182.09 (1% of $36,418 liq = $364.18, cap 5% eq $528.68, 95% cash $10,044.98; binding: 1% liq; x0.5 young pool <1h (age 7m) from $364.18); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +75.18% (need +50..+300), 1h +341% (need <= +3500); F2 PASS vol1h/liq 1.48 (need >=0.82); F3 PASS liq $36,418 (need >=$20k); F4 PASS buys/sells 107/45=2.38 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.91e-05->5.31e-05 (+8.1%, need -5%..+10%), liq $36,418->$37,457 (+2.9%, need >=-5%), 5m +89.44% (need +50..+300), buys/sells 109/45=2.42 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 8.013e-05; price 6.514e-05) | TP1 leg: sold 50% at 7.293e-05 for $57.86 (P&L $+12.33); total trade P&L $+18.47

## Mistake
None (win +20.3%, $+18.47): Trailing stop hit (runner 15% below peak 8.013e-05; price 6.514e-05) | TP1 leg: sold 50% at 7.293e-05 for $57.86 (P&L $+12.33); total trade P&L $+18.47. trail exit -18.7% from peak 8.013e-05 (peak +39.9% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #91 closed 919 min earlier (loss)

## Lesson
What worked: entry score 15.24, liq $36,418; 5m +75.18% / 1h +341%; vol1h/liq 1.48; 1h buys/sells 107/45; held 2m 00s; trail exit -18.7% from peak 8.013e-05 (peak +39.9% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #91 closed 919 min earlier (loss). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xd122f47a4304e02a0d6172845584b2988d45f0d49777684ef3f31ae637407336
