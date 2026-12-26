---
trade: 103
run: 2
symbol: "ETHR"
name: "ethresearchbot"
contract: "0xDa1EF4105f709e1877B1B178D584bbA7053E5Efc"
pair: "0x0243c9a551f15e8b364cf2cdc874f597fc2cf7776fd0203f98e4e50ab250f4d8"
result: "win"
pnl_usd: 48.290618
pnl_pct: 26.020054
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.304e-04; price 1.058e-04) | TP1 leg: sold 50% at 9.611e-05 for $111.34 (P&L $+18.54); total trade P&L $+48.29"
entry_time: "2026-12-22T09:58:00-05:00"
exit_time: "2026-12-22T10:06:55.002443-05:00"
entry_price: 8e-05
exit_price: 0.000105
usd_in: 185.59
hold_time: "8m 55s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 37118.34
peak_price: 0.00013
max_drawdown_pct: -18.841625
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
smart_wallet_count: 39
smart_wallets: ["0xa1fa3fe5652084354658da320bab57f187eb2042", "0x37629c7cd7b6665af15e7fb039bb873858a57d8a", "0x57096b0134474f274b0c316bc9359cf324f99c65", "0xe142c48a8d0abf545727713aeabd6de25428f2a1", "0x0b2140168affffd67b284421318192de5580bae2", "0x64ea411d3ac4cdd560c28642ee3df82ae7a0655f", "0x52a7fd3e7bad2d7081ba3f3d8bd84e49863b6a9a", "0x5ad6b9d73c414b03c809cafd3ca0f18a52ee1813", "0x418c00983a4873e18911bfadb5f321875d0fdb83", "0x30d3d6a1c5f9850d15acb45092fcedc722c36955", "0x3067b864284298e7d0fa3cb8c4f8dd854b947bf8", "0x4e78879600189f57f5d5966289b750b4e8b34144", "0x49e3ff14db7d05279b4bceb3df824fb7dd72e6ed", "0x59b9981a8c4d2d3838ae693892c7d383ae3a7b13", "0x0e789493126274360bc102c08c718ec177f28b19", "0xceeeab0244861720f6e220e5ee61466c63ca6cc2", "0x47bfbf1d82532487b5b4cfcfa26583e50c0f241a", "0x03c9dc972bd01895b501c3713fd16286934c7c5e", "0x1c86098c358b50be4d50c1f36dd2be2b4ee01207", "0x5ed01d054c2d6bcba90a00ab78a3d2ecdf002255", "0x61009e7d09ce7f48eab8ddbced62e15363d9da36", "0x6bdef6c145586a0703f39840ac17593939f9f5c6", "0xbb13ba944436b9c5cd8da9ad265cd51169b885d0", "0xbd7f1a9f62782a8a4d56f4bd8fee0867f1a1993e", "0xd9864f0798487b84956fd0487474de57369537d6", "0xe2e4fa6b44a3d68af7c2421329234340c0899b70", "0xfda29d1ea67cccef79d7b9cb38126afecbb0af52", "0x03a0f7ceaaa24970d39f75d28ece6dafedbd8c87", "0xc965b0d70daf84bf3419236cc394de67aa65037b", "0x7ae2dd5117f54c94c421b7a362eeda3ce7b11598", "0x471af654d2441ddb8de22642354557e5aada97f5", "0x54291a96e4b834478a68aef6dcf437b742d6b2de", "0xe461c19418511e36012610600f304273bc28488c", "0xcb266310791133897c6b411c88e8caa3da808153", "0x3d1fac0edd0775d99aa2a92a77ad36dfab82766a", "0xa4f83c391db135583cc598231a9137fd98513077", "0xff40cf15dd697e6de8703a81256a48513ffa18a9", "0xb7dfca815b1c93f6a922b7fa70f60ff3b18bdc3f", "0xf49f631593db2ded7cb3b509f6fc510aa45710fc"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T103 ETHR

Coin: [[ETHR-da1e5efc]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +26.02% ($+48.2906)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +287% (need +50..+300), 1h +1229% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.30 (need >=0.82)
- [[Rule F3]] **PASS**: liq $37,118 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 128/40=3.20 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.847e-05->7.912e-05 (+0.8%, need -5%..+10%), liq $37,118->$37,295 (+0.5%, need >=-5%), 5m +290% (need +50..+300), buys/sells 129/40=3.23 (need >=2)
- [[Rule b]] **PASS**: score 16.7 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 39 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1229% 5m +287%, 1h buys/sells 128/40, vol1h/liq 1.30, score 16.7; smart wallets 39 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $185.59 (1% of $37,118 liq = $371.18, cap 5% eq $526.78, 95% cash $10,008.87; binding: 1% liq; x0.5 young pool <1h (age 6m) from $371.18); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +287% (need +50..+300), 1h +1229% (need <= +3500); F2 PASS vol1h/liq 1.30 (need >=0.82); F3 PASS liq $37,118 (need >=$20k); F4 PASS buys/sells 128/40=3.20 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.847e-05->7.912e-05 (+0.8%, need -5%..+10%), liq $37,118->$37,295 (+0.5%, need >=-5%), 5m +290% (need +50..+300), buys/sells 129/40=3.23 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.304e-04; price 1.058e-04) | TP1 leg: sold 50% at 9.611e-05 for $111.34 (P&L $+18.54); total trade P&L $+48.29

## Mistake
None (win +26.0%, $+48.29): Trailing stop hit (runner 15% below peak 1.304e-04; price 1.058e-04) | TP1 leg: sold 50% at 9.611e-05 for $111.34 (P&L $+18.54); total trade P&L $+48.29. trail exit -18.8% from peak 0.0001304 (peak +63.5% vs entry)

## Lesson
What worked: entry score 16.7, liq $37,118; 5m +287% / 1h +1229%; vol1h/liq 1.3; 1h buys/sells 128/40; held 8m 55s; trail exit -18.8% from peak 0.0001304 (peak +63.5% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x0243c9a551f15e8b364cf2cdc874f597fc2cf7776fd0203f98e4e50ab250f4d8
