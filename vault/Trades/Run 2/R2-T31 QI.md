---
trade: 31
run: 2
symbol: "QI"
name: "Quantum Inu"
contract: "0x05FC670Ee1581FBA0F25715d878Cc5bE8408375e"
pair: "0x55ff2cfc198bb32d9fa6a3d12e0b332a5d4cac9168f746f7cb572acba0c7f502"
result: "loss"
pnl_usd: -3.683113
pnl_pct: -1.983154
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 1.040e-04 <= stop 1.073e-04 = entry +2%, armed 23:53:51)"
entry_time: "2026-12-04T23:51:43-05:00"
exit_time: "2026-12-04T23:54:13.280589-05:00"
entry_price: 0.000105
exit_price: 0.000103
usd_in: 185.72
hold_time: "2m 30s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 37142.77
peak_price: 0.000118
max_drawdown_pct: -11.948777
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
smart_wallet_count: 42
smart_wallets: ["0x00307064ed27da59791a1a63ff3f3515bf4d84bd", "0x2cdb2119a0aebdbc23b07f5d056d61ebd16c1d4a", "0x07189de5fd79056213b7b4450c1aa195062b7181", "0x268d76fde8c7dad711eec73f1304e0be3dd88ba0", "0xc98210e28ef07b3b48e2cd5f670e8198b4dccee7", "0x94d987b89e9a6164be57ed65771dcf91754ebd2a", "0xde997233bbd685be8907479c1081733ca1c0f25c", "0x0a5817b86de78ea1ebccdf4d19a1215fb6f790f9", "0xd3dfb4913a793ad43e0092ff8a68e054f79a44f0", "0xa0c99a87a27c0f827e606aaacd1cf9ad1e0de79c", "0xe18da88cb5e000750c11050b24cd4a700a2ae072", "0xa2b944cd37af0984b7e950fe023785e4879517e5", "0x2292e4787c29775fc2622bed96ebbc553a7f37f8", "0x85ed70ff7b0917b519e45c1420e43fdb798fad78", "0x05e74bdcf2928bb7eddb616acc70ba03fd4b42ad", "0x063ac9dacbd8e12978d85e0b4cecaa6cd0a9cf53", "0x034ecd07088ca7d1053b8e974b098ae7bb927dff", "0x1851c20a4dd4815dd584b75ad959bf1061cceb95", "0x8faa54568b6235f19251cf7b2e8dd0aa7dfe4b3c", "0x1c8185ab6152560dc20a6f7f32352b5f7f24bb3b", "0x9e3d4dab1f23b133be8f27cbfb311176cfa71441", "0x9d9d2bf6a3aa93bb08d2b427c2bf3fb1f9bed829", "0x2a54c78caf8002619f180c3c5da797c8028f3758", "0x388aa9c43cfbee6aeb28d9dbc8d8fb80dd4a1a7a", "0xe663b68f0a2203255057e6b393c4cab29ba09294", "0x4f5b88c202a187a755f8fa9a5aac2840af93ff0f", "0xc8d42cf03df9b80698e65edf4acf65128738eca3", "0xdbb5523aa72d168a9b9bb4eb07aea6fed9a10841", "0xd55c0806494fc3d6eb4f17ed5fb76522fa23add5", "0x52a02b477c42f0cba628431498ac265857666b2d", "0xc1b6c37e86d9ac514f84fd7336d712522a9f63ea", "0x6cf883813981b910c0926b09d4a79527fc1d600a", "0x08046ff19073205601a2a86d8d0711729f3a2fe1", "0x6ec009faf6377db2ff9f1906ed1c07e500244aa0", "0x4919440436a35f18ea0177b59cccb9ebd47711e9", "0xe091e0505714bc2f31dd60f71f58d944b3d4b5cc", "0x59f14ca57c46c1a42416badd4bae7b5a46ff1fa1", "0x70525adb7aa0791a339e52f836e02b3f249a20c6", "0x8ea2dc86e011b3771256bc8acad0d7a3688229a8", "0xe6f96e8ddef92a10eaa1730e028e0200f42ddb9d", "0xc9d305f2079c39316017ee9f52e97c878755f7b1", "0x3a91e32e6742d781569afa8ff250a251fadb05f3"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/breakeven"]
---
# R2-T31 QI

Coin: [[QI-05fc375e]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -1.98% ($-3.6831)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +139% (need +50..+150)
- [[Rule F2]] **PASS**: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] **PASS**: liq $37,143 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 104/42=2.48 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001016->9.807e-05 (-3.5%, need -5%..+10%), liq $37,143->$36,424 (-1.9%, need >=-5%), 5m +130% (need +50..+150), buys/sells 105/44=2.39 (need >=2)
- [[Rule b]] **PASS**: score 15.1 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 42 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +2312% 5m +139%, 1h buys/sells 104/42, vol1h/liq 1.15, score 15.1; smart wallets 42 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $185.72 (1% of $37,143 liq = $371.43, cap 5% eq $538.94, 95% cash $10,015.14; binding: 1% liq; x0.5 young pool <1h (age 10m) from $371.43); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +139% (need +50..+150); F2 PASS vol1h/liq 1.15 (need >=0.82); F3 PASS liq $37,143 (need >=$30k); F4 PASS buys/sells 104/42=2.48 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001016->9.807e-05 (-3.5%, need -5%..+10%), liq $37,143->$36,424 (-1.9%, need >=-5%), 5m +130% (need +50..+150), buys/sells 105/44=2.39 (need >=2)

## Exit
Breakeven stop hit (price 1.040e-04 <= stop 1.073e-04 = entry +2%, armed 23:53:51)

## Mistake
Loss -2.0% ($-3.68): Breakeven stop hit (price 1.040e-04 <= stop 1.073e-04 = entry +2%, armed 23:53:51). stop gap: market 0.000104 was 3.0% below the stop 0.0001073; filled -2.0% vs planned -10%. Entry facts: entry score 15.1, liq $37,143; 5m +139% / 1h +2312%; vol1h/liq 1.15; 1h buys/sells 104/42; held 2m 30s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x55ff2cfc198bb32d9fa6a3d12e0b332a5d4cac9168f746f7cb572acba0c7f502
