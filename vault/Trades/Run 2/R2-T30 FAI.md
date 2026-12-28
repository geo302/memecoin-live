---
trade: 30
run: 2
symbol: "FAI"
name: "Fetch AI"
contract: "0x8d378a3Ed616b170765349F7780323fe342D3EEd"
pair: "0xf37a95e5fa906ee5104acc135be7d2c8cbaa6e3ce51e8574d469cf3855dd3147"
result: "win"
pnl_usd: 25.297836
pnl_pct: 11.18087
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.424e-04; price 1.203e-04) | TP1 leg: sold 50% at 1.366e-04 for $133.71 (P&L $+20.58); total trade P&L $+25.30"
entry_time: "2026-12-04T08:37:06-05:00"
exit_time: "2026-12-04T08:39:51.000612-05:00"
entry_price: 0.000115
exit_price: 0.00012
usd_in: 226.26
hold_time: "2m 45s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 45252.33
peak_price: 0.000142
max_drawdown_pct: -15.514833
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
smart_wallets: ["0xa630f85ff21fa0903072e476ba789e6a482688ee", "0xa1fa3fe5652084354658da320bab57f187eb2042", "0x37629c7cd7b6665af15e7fb039bb873858a57d8a", "0xe142c48a8d0abf545727713aeabd6de25428f2a1", "0x0b2140168affffd67b284421318192de5580bae2", "0x52a7fd3e7bad2d7081ba3f3d8bd84e49863b6a9a", "0x5ad6b9d73c414b03c809cafd3ca0f18a52ee1813", "0x418c00983a4873e18911bfadb5f321875d0fdb83", "0x30d3d6a1c5f9850d15acb45092fcedc722c36955", "0xb983c8f62670e15dec1fd0db02da8c315654a0bd", "0x49e3ff14db7d05279b4bceb3df824fb7dd72e6ed", "0xc9e002c7df9f1040708cefd18b58856efbfe5e25", "0x5510242b6a1107bcd9d0403a6f81f7133520e576", "0x59b9981a8c4d2d3838ae693892c7d383ae3a7b13", "0x0e789493126274360bc102c08c718ec177f28b19", "0x47bfbf1d82532487b5b4cfcfa26583e50c0f241a", "0xceeeab0244861720f6e220e5ee61466c63ca6cc2", "0xf49f631593db2ded7cb3b509f6fc510aa45710fc", "0x03a0f7ceaaa24970d39f75d28ece6dafedbd8c87", "0xc965b0d70daf84bf3419236cc394de67aa65037b", "0x7ae2dd5117f54c94c421b7a362eeda3ce7b11598", "0xfecbd23a034f3285717c6b5b96c0f1acd32d7fb0", "0x55d100b56c2471810842ef7eb5c17afb774f014a", "0x54291a96e4b834478a68aef6dcf437b742d6b2de", "0xe461c19418511e36012610600f304273bc28488c", "0xcb266310791133897c6b411c88e8caa3da808153", "0x3d1fac0edd0775d99aa2a92a77ad36dfab82766a", "0xa4f83c391db135583cc598231a9137fd98513077", "0x471af654d2441ddb8de22642354557e5aada97f5", "0xff40cf15dd697e6de8703a81256a48513ffa18a9", "0xb7dfca815b1c93f6a922b7fa70f60ff3b18bdc3f", "0xe9a8e0b29293b10c39970d4f236eb12ed1882d75", "0xda3d1f5039a730cf4ffc5b8e7937a8aa39f20b6b", "0x7be77cb3991b639ad6d26a4350f8435ebb6cdfef", "0x31176233bc2a34ab3152d04a81373a05d303a6d8", "0xe2876b37b8a36062ef0adfb09278ecf93822c63f", "0x9ccd44687386dd368d774ab9d324b40aa056c730"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T30 FAI

Coin: [[FAI-8d373eed]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +11.18% ($+25.2978)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +135% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] **PASS**: liq $45,252 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 124/47=2.64 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001045->0.0001101 (+5.4%, need -5%..+10%), liq $45,252->$46,522 (+2.8%, need >=-5%), 5m +147% (need +50..+150), buys/sells 129/50=2.58 (need >=2)
- [[Rule b]] **PASS**: score 15.36 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 37 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1558% 5m +135%, 1h buys/sells 124/47, vol1h/liq 1.08, score 15.36; smart wallets 37 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $226.26 (1% of $45,252 liq = $452.52, cap 5% eq $539.25, 95% cash $9,991.11; binding: 1% liq; x0.5 young pool <1h (age 8m) from $452.52); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +135% (need +50..+150); F2 PASS vol1h/liq 1.08 (need >=0.82); F3 PASS liq $45,252 (need >=$30k); F4 PASS buys/sells 124/47=2.64 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001045->0.0001101 (+5.4%, need -5%..+10%), liq $45,252->$46,522 (+2.8%, need >=-5%), 5m +147% (need +50..+150), buys/sells 129/50=2.58 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.424e-04; price 1.203e-04) | TP1 leg: sold 50% at 1.366e-04 for $133.71 (P&L $+20.58); total trade P&L $+25.30

## Mistake
None (win +11.2%, $+25.30): Trailing stop hit (runner 15% below peak 1.424e-04; price 1.203e-04) | TP1 leg: sold 50% at 1.366e-04 for $133.71 (P&L $+20.58); total trade P&L $+25.30. trail exit -15.5% from peak 0.0001424 (peak +23.8% vs entry)

## Lesson
What worked: entry score 15.36, liq $45,252; 5m +135% / 1h +1558%; vol1h/liq 1.08; 1h buys/sells 124/47; held 2m 45s; trail exit -15.5% from peak 0.0001424 (peak +23.8% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xf37a95e5fa906ee5104acc135be7d2c8cbaa6e3ce51e8574d469cf3855dd3147
