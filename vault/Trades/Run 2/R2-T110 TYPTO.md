---
trade: 110
run: 2
symbol: "TYPTO"
name: "Type Together"
contract: "0x2e3538e61b3054416c1c61738eEa50aB826c920d"
pair: "0xe70e4661f964ff109544cde44a7e27bdccd328a09b906b9dad3064bcdbe1cf51"
result: "loss"
pnl_usd: -4.671037
pnl_pct: -1.84772
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 6.962e-05 <= stop 7.974e-05)"
entry_time: "2026-12-24T07:31:43-05:00"
exit_time: "2026-12-24T07:31:45.339138-05:00"
entry_price: 8.6e-05
exit_price: 8.4e-05
usd_in: 252.8
hold_time: "0m 02s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 50560.38
peak_price: 8.6e-05
max_drawdown_pct: -18.803238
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
smart_wallets: ["0x896137f2d1a08650f32920f8b6cebb9351ad8bc9", "0xbce565f68522b2dd0e9e303103aa882253449aa8", "0x74b60a430f152a6a5a566396abdb9d45c64fcc34", "0xa5bb302214d1af70776031e12319dac00cc068c3", "0x4de5bf3204d589ec56f2e47b28881910cd281346", "0x87e120224c6261c7931970d24a7ae3191c1cc6b5", "0x4b980788e7a95a917ff42119a9e7b256294f009e", "0xa630f85ff21fa0903072e476ba789e6a482688ee", "0xa1fa3fe5652084354658da320bab57f187eb2042", "0x37629c7cd7b6665af15e7fb039bb873858a57d8a", "0x57096b0134474f274b0c316bc9359cf324f99c65", "0xe142c48a8d0abf545727713aeabd6de25428f2a1", "0x0b2140168affffd67b284421318192de5580bae2", "0x64ea411d3ac4cdd560c28642ee3df82ae7a0655f", "0x52a7fd3e7bad2d7081ba3f3d8bd84e49863b6a9a", "0x5ad6b9d73c414b03c809cafd3ca0f18a52ee1813", "0xb983c8f62670e15dec1fd0db02da8c315654a0bd", "0x3067b864284298e7d0fa3cb8c4f8dd854b947bf8", "0x4e78879600189f57f5d5966289b750b4e8b34144", "0x49e3ff14db7d05279b4bceb3df824fb7dd72e6ed", "0xc9e002c7df9f1040708cefd18b58856efbfe5e25", "0x5510242b6a1107bcd9d0403a6f81f7133520e576", "0x59b9981a8c4d2d3838ae693892c7d383ae3a7b13", "0x0e789493126274360bc102c08c718ec177f28b19", "0xceeeab0244861720f6e220e5ee61466c63ca6cc2", "0x47bfbf1d82532487b5b4cfcfa26583e50c0f241a", "0xf49f631593db2ded7cb3b509f6fc510aa45710fc", "0xc965b0d70daf84bf3419236cc394de67aa65037b", "0x7ae2dd5117f54c94c421b7a362eeda3ce7b11598", "0xfecbd23a034f3285717c6b5b96c0f1acd32d7fb0", "0x55d100b56c2471810842ef7eb5c17afb774f014a", "0xc8f69b80c1b8f4cb1ee532e2e7a2ca458bd6e154", "0xdb604751170847aa12dc2376b17757edaae78a49", "0x471af654d2441ddb8de22642354557e5aada97f5", "0x54291a96e4b834478a68aef6dcf437b742d6b2de"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T110 TYPTO

Coin: [[TYPTO-2e35920d]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -1.85% ($-4.6710)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +201% (need +50..+300), 1h +689% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] **PASS**: liq $50,560 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 96/47=2.04 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 8.634e-05->8.818e-05 (+2.1%, need -5%..+10%), liq $50,560->$51,211 (+1.3%, need >=-5%), 5m +226% (need +50..+300), buys/sells 97/47=2.06 (need >=2)
- [[Rule b]] **PASS**: score 14.02 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 35 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +689% 5m +201%, 1h buys/sells 96/47, vol1h/liq 0.94, score 14.02; smart wallets 35 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $252.80 (1% of $50,560 liq = $505.60, cap 5% eq $529.71, 95% cash $10,064.46; binding: 1% liq; x0.5 young pool <1h (age 7m) from $505.60); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +201% (need +50..+300), 1h +689% (need <= +3500); F2 PASS vol1h/liq 0.94 (need >=0.82); F3 PASS liq $50,560 (need >=$20k); F4 PASS buys/sells 96/47=2.04 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 8.634e-05->8.818e-05 (+2.1%, need -5%..+10%), liq $50,560->$51,211 (+1.3%, need >=-5%), 5m +226% (need +50..+300), buys/sells 97/47=2.06 (need >=2)

## Exit
Stop-loss hit (price 6.962e-05 <= stop 7.974e-05)

## Mistake
Loss -1.8% ($-4.67): Stop-loss hit (price 6.962e-05 <= stop 7.974e-05). stop gap: market 6.962e-05 was 12.7% below the stop 7.974e-05; filled -1.8% vs planned -10%. Entry facts: entry score 14.02, liq $50,560; 5m +201% / 1h +689%; vol1h/liq 0.94; 1h buys/sells 96/47; held 0m 02s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xe70e4661f964ff109544cde44a7e27bdccd328a09b906b9dad3064bcdbe1cf51
