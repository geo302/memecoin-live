---
trade: 81
run: 2
symbol: "IQG"
name: "Infinite Quadra Glitch"
contract: "0x27917cccAD0b8DC4556236B4FD566F6DdC865f0E"
pair: "0x3a3e2a87e659f61fe8d769111baaab802fe858abb64dfe94b30b9e439b1164b8"
result: "loss"
pnl_usd: -0.04222
pnl_pct: -0.082656
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 2.877e-05 <= stop 2.925e-05 = entry +2%, armed 08:33:37)"
entry_time: "2026-12-18T08:32:34-05:00"
exit_time: "2026-12-18T08:34:06.016532-05:00"
entry_price: 2.9e-05
exit_price: 2.9e-05
usd_in: 51.08
hold_time: "1m 32s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 20432.07
peak_price: 3.2e-05
max_drawdown_pct: -9.414949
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
smart_wallet_count: 38
smart_wallets: ["0x00307064ed27da59791a1a63ff3f3515bf4d84bd", "0x07189de5fd79056213b7b4450c1aa195062b7181", "0x1d6c55af559629b8588dbd2e450fc73041a7de23", "0xc98210e28ef07b3b48e2cd5f670e8198b4dccee7", "0x94d987b89e9a6164be57ed65771dcf91754ebd2a", "0xde997233bbd685be8907479c1081733ca1c0f25c", "0xf365a74cad47fd0fa1c9a783c1d15b9274d29792", "0x0a5817b86de78ea1ebccdf4d19a1215fb6f790f9", "0x488cbc94885ee59da247100f9b55d415274de7a5", "0x268d76fde8c7dad711eec73f1304e0be3dd88ba0", "0x84da31bac82feb5dc850584c0a5708e242f9e1fa", "0xa0c99a87a27c0f827e606aaacd1cf9ad1e0de79c", "0xe18da88cb5e000750c11050b24cd4a700a2ae072", "0xa2b944cd37af0984b7e950fe023785e4879517e5", "0x2292e4787c29775fc2622bed96ebbc553a7f37f8", "0x05e74bdcf2928bb7eddb616acc70ba03fd4b42ad", "0x063ac9dacbd8e12978d85e0b4cecaa6cd0a9cf53", "0x034ecd07088ca7d1053b8e974b098ae7bb927dff", "0x1851c20a4dd4815dd584b75ad959bf1061cceb95", "0x6cf883813981b910c0926b09d4a79527fc1d600a", "0x8faa54568b6235f19251cf7b2e8dd0aa7dfe4b3c", "0x73597b8546c031acc546c9dc0d3eecc1ee785625", "0x9e3d4dab1f23b133be8f27cbfb311176cfa71441", "0x2a54c78caf8002619f180c3c5da797c8028f3758", "0x388aa9c43cfbee6aeb28d9dbc8d8fb80dd4a1a7a", "0xd3dfb4913a793ad43e0092ff8a68e054f79a44f0", "0x9d9d2bf6a3aa93bb08d2b427c2bf3fb1f9bed829", "0xe663b68f0a2203255057e6b393c4cab29ba09294", "0x4f5b88c202a187a755f8fa9a5aac2840af93ff0f", "0xc8d42cf03df9b80698e65edf4acf65128738eca3", "0xd55c0806494fc3d6eb4f17ed5fb76522fa23add5", "0xdc5cc5147e1a7f566362b9ddbb209f20482a066c", "0x08046ff19073205601a2a86d8d0711729f3a2fe1", "0x1c8185ab6152560dc20a6f7f32352b5f7f24bb3b", "0x6ec009faf6377db2ff9f1906ed1c07e500244aa0", "0x70525adb7aa0791a339e52f836e02b3f249a20c6", "0x8ea2dc86e011b3771256bc8acad0d7a3688229a8", "0xe6f96e8ddef92a10eaa1730e028e0200f42ddb9d"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/breakeven"]
---
# R2-T81 IQG

Coin: [[IQG-27915f0e]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -0.08% ($-0.0422)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +71.7% (need +50..+300), 1h +335% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] **PASS**: liq $20,432 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 83/36=2.31 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 2.805e-05->2.805e-05 (+0.0%, need -5%..+10%), liq $20,432->$20,432 (+0.0%, need >=-5%), 5m +72.14% (need +50..+300), buys/sells 83/36=2.31 (need >=2)
- [[Rule b]] **PASS**: score 14.45 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 38 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +335% 5m +71.7%, 1h buys/sells 83/36, vol1h/liq 0.83, score 14.45; smart wallets 38 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $102.16 (1% of $20,432 liq = $204.32, cap 5% eq $533.01, 95% cash $10,127.10; binding: 1% liq; x0.5 young pool <1h (age 9m) from $204.32); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +71.7% (need +50..+300), 1h +335% (need <= +3500); F2 PASS vol1h/liq 0.83 (need >=0.82); F3 PASS liq $20,432 (need >=$20k); F4 PASS buys/sells 83/36=2.31 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 2.805e-05->2.805e-05 (+0.0%, need -5%..+10%), liq $20,432->$20,432 (+0.0%, need >=-5%), 5m +72.14% (need +50..+300), buys/sells 83/36=2.31 (need >=2)

## Exit
Breakeven stop hit (price 2.877e-05 <= stop 2.925e-05 = entry +2%, armed 08:33:37)

## Mistake
Loss -0.1% ($-0.04): Breakeven stop hit (price 2.877e-05 <= stop 2.925e-05 = entry +2%, armed 08:33:37). stop gap: market 2.877e-05 was 1.6% below the stop 2.925e-05; filled -0.1% vs planned -10%. Entry facts: entry score 14.45, liq $20,432; 5m +71.7% / 1h +335%; vol1h/liq 0.83; 1h buys/sells 83/36; held 1m 32s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x3a3e2a87e659f61fe8d769111baaab802fe858abb64dfe94b30b9e439b1164b8
