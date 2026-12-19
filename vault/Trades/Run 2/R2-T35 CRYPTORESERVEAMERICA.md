---
trade: 35
run: 2
symbol: "CRYPTO RESERVE AMERICAN"
name: "ACR"
contract: "0x00723079Ba882eE64Da2d4DE0bE0722cB7426953"
pair: "0x2680b1c675aac7d94e71951d6027da8031908ee54929809f5d7422b1cd30a414"
result: "loss"
pnl_usd: -3.507448
pnl_pct: -2.614377
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 5.199e-05 <= stop 5.399e-05 = entry +2%, armed 04:05:47)"
entry_time: "2026-12-06T04:00:11-05:00"
exit_time: "2026-12-06T04:14:48.935463-05:00"
entry_price: 5.3e-05
exit_price: 5.2e-05
usd_in: 134.16
hold_time: "14m 37s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 26832.32
peak_price: 6.1e-05
max_drawdown_pct: -14.245969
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
smart_wallet_count: 40
smart_wallets: ["0x57096b0134474f274b0c316bc9359cf324f99c65", "0xe142c48a8d0abf545727713aeabd6de25428f2a1", "0x0b2140168affffd67b284421318192de5580bae2", "0x64ea411d3ac4cdd560c28642ee3df82ae7a0655f", "0x52a7fd3e7bad2d7081ba3f3d8bd84e49863b6a9a", "0x5ad6b9d73c414b03c809cafd3ca0f18a52ee1813", "0x418c00983a4873e18911bfadb5f321875d0fdb83", "0x30d3d6a1c5f9850d15acb45092fcedc722c36955", "0xb983c8f62670e15dec1fd0db02da8c315654a0bd", "0x4e78879600189f57f5d5966289b750b4e8b34144", "0x49e3ff14db7d05279b4bceb3df824fb7dd72e6ed", "0xc9e002c7df9f1040708cefd18b58856efbfe5e25", "0x5510242b6a1107bcd9d0403a6f81f7133520e576", "0x0e789493126274360bc102c08c718ec177f28b19", "0xceeeab0244861720f6e220e5ee61466c63ca6cc2", "0x47bfbf1d82532487b5b4cfcfa26583e50c0f241a", "0x03a0f7ceaaa24970d39f75d28ece6dafedbd8c87", "0xc965b0d70daf84bf3419236cc394de67aa65037b", "0xfecbd23a034f3285717c6b5b96c0f1acd32d7fb0", "0x55d100b56c2471810842ef7eb5c17afb774f014a", "0x471af654d2441ddb8de22642354557e5aada97f5", "0xe461c19418511e36012610600f304273bc28488c", "0xcb266310791133897c6b411c88e8caa3da808153", "0x3d1fac0edd0775d99aa2a92a77ad36dfab82766a", "0xa4f83c391db135583cc598231a9137fd98513077", "0xff40cf15dd697e6de8703a81256a48513ffa18a9", "0xb7dfca815b1c93f6a922b7fa70f60ff3b18bdc3f", "0xe9a8e0b29293b10c39970d4f236eb12ed1882d75", "0xda3d1f5039a730cf4ffc5b8e7937a8aa39f20b6b", "0x5f26edd5d93ac2b491d9a5e1aa1ff0269c54c458", "0x7be77cb3991b639ad6d26a4350f8435ebb6cdfef", "0x31176233bc2a34ab3152d04a81373a05d303a6d8", "0x9ccd44687386dd368d774ab9d324b40aa056c730", "0xd5ebbf4ffda5083067b610ccbdb521d6a8411ca2", "0xaadc46a8eb616000e676e4ded19c6ef3daabd318", "0x708f7c12b744d88907dc3223ad852ebb5d69f5ca", "0x22c748c16250ff9c34739778420c37d0ba31c0bd", "0xa630f85ff21fa0903072e476ba789e6a482688ee", "0xc5c3ef57a2740efef785800d0317742a09507c93", "0xe232ca3a5bf65fa08e9820db5767ec62f2e242c2"]
f7_gp_buy_tax_pct: 0.0
f7_gp_sell_tax_pct: 0.0
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/breakeven"]
---
# R2-T35 CRYPTORESERVEAMERICA

Coin: [[CRYPTORESERVEAMERICA-00726953]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -2.61% ($-3.5074)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +62.47% (need +50..+300)
- [[Rule F2]] **PASS**: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] **PASS**: liq $26,832 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 95/47=2.02 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 4.905e-05->5.254e-05 (+7.1%, need -5%..+10%), liq $26,832->$27,956 (+4.2%, need >=-5%), 5m +74.03% (need +50..+300), buys/sells 96/47=2.04 (need >=2)
- [[Rule b]] **PASS**: score 14.0 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 40 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## Why I entered
winner_pattern: 1h +836% 5m +62.47%, 1h buys/sells 95/47, vol1h/liq 0.95, score 14.0; smart wallets 40 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $134.16 (1% of $26,832 liq = $268.32, cap 5% eq $523.54, 95% cash $9,947.23; binding: 1% liq; x0.5 young pool <1h (age 31m) from $268.32); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +62.47% (need +50..+300); F2 PASS vol1h/liq 0.95 (need >=0.82); F3 PASS liq $26,832 (need >=$20k); F4 PASS buys/sells 95/47=2.02 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 4.905e-05->5.254e-05 (+7.1%, need -5%..+10%), liq $26,832->$27,956 (+4.2%, need >=-5%), 5m +74.03% (need +50..+300), buys/sells 96/47=2.04 (need >=2)

## Exit
Breakeven stop hit (price 5.199e-05 <= stop 5.399e-05 = entry +2%, armed 04:05:47)

## Mistake
Loss -2.6% ($-3.51): Breakeven stop hit (price 5.199e-05 <= stop 5.399e-05 = entry +2%, armed 04:05:47). stop gap: market 5.199e-05 was 3.7% below the stop 5.399e-05; filled -2.6% vs planned -10%. Entry facts: entry score 14.0, liq $26,832; 5m +62.47% / 1h +836%; vol1h/liq 0.95; 1h buys/sells 95/47; held 14m 37s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x2680b1c675aac7d94e71951d6027da8031908ee54929809f5d7422b1cd30a414
