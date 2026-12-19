---
trade: 16
run: 2
symbol: "Baldwiper"
name: "The bald wiper"
contract: "0xf6BC065ea6BCA032218591e118E6f6e4eb30a1aC"
pair: "0x97cbdc178415281093b71d069bfa6f95313a9343ef5c22c2c090e7f6dd72f51c"
result: "win"
pnl_usd: 14.346863
pnl_pct: 5.498357
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 1.241e-04 <= stop 1.360e-04 = entry +2%, armed 09:36:00, runner after TP1) | TP1 leg: sold 50% at 1.583e-04 for $154.31 (P&L $+23.85); total trade P&L $+14.35"
entry_time: "2026-12-01T09:35:19-05:00"
exit_time: "2026-12-01T09:38:15.661803-05:00"
entry_price: 0.000133
exit_price: 0.000124
usd_in: 260.93
hold_time: "2m 56s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 66625.16
peak_price: 0.000171
max_drawdown_pct: -27.491875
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
smart_wallet_count: 36
smart_wallets: ["0x5960986f1e2e683e3c3badf49264261930b58985", "0x896137f2d1a08650f32920f8b6cebb9351ad8bc9", "0x03c9dc972bd01895b501c3713fd16286934c7c5e", "0x1c86098c358b50be4d50c1f36dd2be2b4ee01207", "0x6bdef6c145586a0703f39840ac17593939f9f5c6", "0x83fcdcc13435f37a7d82c35f32a872f863d76c1a", "0x4fc44b2e3ced10c65a2ec148d3c0a48d4c263449", "0xd73bd5ff25eda2164f789e432357f6445d24e00d", "0x74b60a430f152a6a5a566396abdb9d45c64fcc34", "0xa5bb302214d1af70776031e12319dac00cc068c3", "0xbce565f68522b2dd0e9e303103aa882253449aa8", "0x4de5bf3204d589ec56f2e47b28881910cd281346", "0x87e120224c6261c7931970d24a7ae3191c1cc6b5", "0xa49d901a55fe206e29cbaab57473e1c132c9ba19", "0xc8f69b80c1b8f4cb1ee532e2e7a2ca458bd6e154", "0xdb604751170847aa12dc2376b17757edaae78a49", "0xa630f85ff21fa0903072e476ba789e6a482688ee", "0xa1fa3fe5652084354658da320bab57f187eb2042", "0xe142c48a8d0abf545727713aeabd6de25428f2a1", "0x64ea411d3ac4cdd560c28642ee3df82ae7a0655f", "0x52a7fd3e7bad2d7081ba3f3d8bd84e49863b6a9a", "0x5ad6b9d73c414b03c809cafd3ca0f18a52ee1813", "0x418c00983a4873e18911bfadb5f321875d0fdb83", "0x30d3d6a1c5f9850d15acb45092fcedc722c36955", "0xb983c8f62670e15dec1fd0db02da8c315654a0bd", "0x3067b864284298e7d0fa3cb8c4f8dd854b947bf8", "0x4e78879600189f57f5d5966289b750b4e8b34144", "0x49e3ff14db7d05279b4bceb3df824fb7dd72e6ed", "0xc9e002c7df9f1040708cefd18b58856efbfe5e25", "0x5510242b6a1107bcd9d0403a6f81f7133520e576", "0x59b9981a8c4d2d3838ae693892c7d383ae3a7b13", "0x0e789493126274360bc102c08c718ec177f28b19", "0xc965b0d70daf84bf3419236cc394de67aa65037b", "0x7ae2dd5117f54c94c421b7a362eeda3ce7b11598", "0xfecbd23a034f3285717c6b5b96c0f1acd32d7fb0", "0x55d100b56c2471810842ef7eb5c17afb774f014a"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/breakeven"]
---
# R2-T16 Baldwiper

Coin: [[Baldwiper-f6bca1ac]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +5.50% ($+14.3469)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +133% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] **PASS**: liq $66,625 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 120/50=2.40 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001294->0.0001293 (-0.1%, need -5%..+10%), liq $66,625->$66,610 (-0.0%, need >=-5%), 5m +133% (need +50..+150), buys/sells 121/51=2.37 (need >=2)
- [[Rule b]] **PASS**: score 14.64 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 36 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +989% 5m +133%, 1h buys/sells 120/50, vol1h/liq 0.84, score 14.64; smart wallets 36 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $260.93 (1% of $66,625 liq = $666.25, cap 5% eq $521.86, 95% cash $9,915.26; binding: cap 5% eq; x0.5 young pool <1h (age 7m) from $521.86); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +133% (need +50..+150); F2 PASS vol1h/liq 0.84 (need >=0.82); F3 PASS liq $66,625 (need >=$30k); F4 PASS buys/sells 120/50=2.40 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001294->0.0001293 (-0.1%, need -5%..+10%), liq $66,625->$66,610 (-0.0%, need >=-5%), 5m +133% (need +50..+150), buys/sells 121/51=2.37 (need >=2)

## Exit
Breakeven stop hit (price 1.241e-04 <= stop 1.360e-04 = entry +2%, armed 09:36:00, runner after TP1) | TP1 leg: sold 50% at 1.583e-04 for $154.31 (P&L $+23.85); total trade P&L $+14.35

## Mistake
None (win +5.5%, $+14.35): Breakeven stop hit (price 1.241e-04 <= stop 1.360e-04 = entry +2%, armed 09:36:00, runner after TP1) | TP1 leg: sold 50% at 1.583e-04 for $154.31 (P&L $+23.85); total trade P&L $+14.35. stop gap: market 0.0001241 was 8.7% below the stop 0.000136; filled +5.5% vs planned -10%

## Lesson
What worked: entry score 14.64, liq $66,625; 5m +133% / 1h +989%; vol1h/liq 0.84; 1h buys/sells 120/50; held 2m 56s; stop gap: market 0.0001241 was 8.7% below the stop 0.000136; filled +5.5% vs planned -10%. Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x97cbdc178415281093b71d069bfa6f95313a9343ef5c22c2c090e7f6dd72f51c
