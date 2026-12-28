---
trade: 107
run: 2
symbol: "GOOSE"
name: "Goose in a raincoat"
contract: "0xb200000000000000000000C6f4C43bd6871Fdc08"
pair: "0x2aa1051dc252f5a88bf49200bbb25ab64bf891f3f7cebd8e90ea6a9585333e4e"
result: "win"
pnl_usd: 49.887881
pnl_pct: 42.851641
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.283e-04; price 1.077e-04) | TP1 leg: sold 50% at 7.792e-05 for $69.83 (P&L $+11.62); total trade P&L $+49.89"
entry_time: "2026-12-22T18:55:30-05:00"
exit_time: "2026-12-22T19:10:53.431862-05:00"
entry_price: 6.5e-05
exit_price: 0.000107
usd_in: 116.42
hold_time: "15m 23s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 46565.66
peak_price: 0.000128
max_drawdown_pct: -16.004163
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
smart_wallet_count: 23
smart_wallets: ["0x26c7fdba435fcb245abe05e1832331e4a25f1288", "0x3a654b67575fe44ac78c899fc164221543de1f13", "0x4c21e578d8081f8d55d0f4b1259e36182e4bbc28", "0x67ca691f4bf87f00a3a5f7485680c8e4a5e96cf8", "0x7c0306c7bd7b894bf99a0876374530941cc56bd0", "0xa2cbae99b0695a9f5bab949934b308cb9756cc85", "0xab4fce6df1b689b430b0fa465b6274d9f954772d", "0xc84b292a5a7196974841261640b4e32c75b05bb0", "0xd73b9d4a8f6cb05de1de27d746a8f99001c6c5f7", "0xeb4723154c61dba7b470420bafac2a88876df3ff", "0x00307064ed27da59791a1a63ff3f3515bf4d84bd", "0x2cdb2119a0aebdbc23b07f5d056d61ebd16c1d4a", "0x07189de5fd79056213b7b4450c1aa195062b7181", "0x488cbc94885ee59da247100f9b55d415274de7a5", "0x94d987b89e9a6164be57ed65771dcf91754ebd2a", "0xde997233bbd685be8907479c1081733ca1c0f25c", "0xf365a74cad47fd0fa1c9a783c1d15b9274d29792", "0x0a5817b86de78ea1ebccdf4d19a1215fb6f790f9", "0x84da31bac82feb5dc850584c0a5708e242f9e1fa", "0xe18da88cb5e000750c11050b24cd4a700a2ae072", "0xa2b944cd37af0984b7e950fe023785e4879517e5", "0xa0c99a87a27c0f827e606aaacd1cf9ad1e0de79c", "0x2292e4787c29775fc2622bed96ebbc553a7f37f8"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T107 GOOSE

Coin: [[GOOSE-b200dc08]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +42.85% ($+49.8879)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +62.04% (need +50..+300), 1h +302% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] **PASS**: liq $46,566 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 76/38=2.00 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.214e-05->6.323e-05 (+1.8%, need -5%..+10%), liq $46,566->$47,121 (+1.2%, need >=-5%), 5m +55.69% (need +50..+300), buys/sells 79/39=2.03 (need >=2)
- [[Rule b]] **PASS**: score 13.94 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 23 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +302% 5m +62.04%, 1h buys/sells 76/38, vol1h/liq 0.94, score 13.94; smart wallets 23 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $232.83 (1% of $46,566 liq = $465.66, cap 5% eq $527.25, 95% cash $10,017.67; binding: 1% liq; x0.5 young pool <1h (age 10m) from $465.66); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +62.04% (need +50..+300), 1h +302% (need <= +3500); F2 PASS vol1h/liq 0.94 (need >=0.82); F3 PASS liq $46,566 (need >=$20k); F4 PASS buys/sells 76/38=2.00 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.214e-05->6.323e-05 (+1.8%, need -5%..+10%), liq $46,566->$47,121 (+1.2%, need >=-5%), 5m +55.69% (need +50..+300), buys/sells 79/39=2.03 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.283e-04; price 1.077e-04) | TP1 leg: sold 50% at 7.792e-05 for $69.83 (P&L $+11.62); total trade P&L $+49.89

## Mistake
None (win +42.9%, $+49.89): Trailing stop hit (runner 15% below peak 1.283e-04; price 1.077e-04) | TP1 leg: sold 50% at 7.792e-05 for $69.83 (P&L $+11.62); total trade P&L $+49.89. trail exit -16.0% from peak 0.0001283 (peak +97.8% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #101 closed 1162 min earlier (win)

## Lesson
What worked: entry score 13.94, liq $46,566; 5m +62.04% / 1h +302%; vol1h/liq 0.94; 1h buys/sells 76/38; held 15m 23s; trail exit -16.0% from peak 0.0001283 (peak +97.8% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #101 closed 1162 min earlier (win). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x2aa1051dc252f5a88bf49200bbb25ab64bf891f3f7cebd8e90ea6a9585333e4e
