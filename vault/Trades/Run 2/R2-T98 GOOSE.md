---
trade: 98
run: 2
symbol: "GOOSE"
name: "Goose in a raincoat"
contract: "0xb200000000000000000000923EF06b38dCb3219d"
pair: "0x4ae7dd873753894764ee3a2d780f2196232955d39297082097c7500b8df881b0"
result: "win"
pnl_usd: 1.735868
pnl_pct: 1.502525
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 6.490e-05 <= stop 7.775e-05 = entry +2%, armed 19:36:19, runner after TP1) | TP1 leg: sold 50% at 9.061e-05 for $68.21 (P&L $+10.44); total trade P&L $+1.74"
entry_time: "2026-12-21T19:33:26-05:00"
exit_time: "2026-12-21T19:39:32.358068-05:00"
entry_price: 7.6e-05
exit_price: 6.5e-05
usd_in: 115.53
hold_time: "6m 06s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 46210.94
peak_price: 9.5e-05
max_drawdown_pct: -31.362719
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
smart_wallet_count: 30
smart_wallets: ["0x8def5c158f95abb65f1594f3a7e4d7c4ed744475", "0x75a6140c94b2d587e0483b83255e099766c7fa46", "0xafca502bd4fe8c7fdd2a9a742c9aff5c5133c516", "0xe1912cd8a39850e59f3c6193794d3e4a5b30ffcf", "0x4d2554659fa2ef60e084e7f0c0d6bc00fab01bb6", "0x7ede547ecc261530d2544f4d0f11e553e4761f38", "0x0a9e06daa1e3c35405f526a2af2fda60971f0a64", "0x8d054c62f000c5e72d685640e565d1438a305900", "0x11f1fdc1d6c09ea16832ea05c4048ad8102379d6", "0x5e42e67fa9701032471553624c9bdd62c6603e4a", "0xc4fc9bc1576c82fe94909b758da70cd005a014e9", "0x7e18239d15157174b99c6d162e5ed6fb9d598761", "0x6ea656ef48ccf08b3794890b7430584baa6778c2", "0x1879c8c65138b839b416738311ce298349922f7c", "0x7e308b36c1590b951f956f5df6d391c28c84e822", "0x88e2901edc821712b8c9edc67b1b00a2160df690", "0xedd6e782437d04a6fe365eb7c6e5cad4a4b1dec4", "0xad6eafc1e74899a2bbe63abfd7368e387e4141dd", "0x99c94e6c36a73103bc101802769b40e091e127ad", "0xc3ade44fdf0c04b8f1aec9554344d30ec2dbaf07", "0x2f460bf5567bb0bcc4aad312eb6bdcb07bfd88b5", "0x5f1dffa6b22f867a47a5d4d497abbce6ca29a362", "0x92604ea72ccf519a2201d4fef65690fd9fb459b6", "0x0feb75095c3ca3f7a184d491c74dbec362104db6", "0x09ba02f5c4cc1cb8f5f9d9f9ff480f22354c2ad2", "0x1ae63874171505044994810e1f2b98901885553e", "0x3ab4e13e8c0a5fe59b2ea240d9474ad3a2eaa1e0", "0x4c160a0eb2b80a7744fd59cd23028ad19faf0a92", "0x66f091549a31fa15a03ba995bbe0dc7b150429c8", "0x5763a1b6064f742944aabc9ae1d3d1979bbae16e"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/breakeven"]
---
# R2-T98 GOOSE

Coin: [[GOOSE-b200219d]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +1.50% ($+1.7359)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +173% (need +50..+300), 1h +561% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] **PASS**: liq $46,211 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 107/51=2.10 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.365e-05->8.068e-05 (+9.5%, need -5%..+10%), liq $46,211->$48,876 (+5.8%, need >=-5%), 5m +199% (need +50..+300), buys/sells 108/51=2.12 (need >=2)
- [[Rule b]] **PASS**: score 14.06 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 30 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +561% 5m +173%, 1h buys/sells 107/51, vol1h/liq 0.86, score 14.06; smart wallets 30 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $231.06 (1% of $46,211 liq = $462.11, cap 5% eq $527.24, 95% cash $10,017.51; binding: 1% liq; x0.5 young pool <1h (age 6m) from $462.11); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +173% (need +50..+300), 1h +561% (need <= +3500); F2 PASS vol1h/liq 0.86 (need >=0.82); F3 PASS liq $46,211 (need >=$20k); F4 PASS buys/sells 107/51=2.10 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.365e-05->8.068e-05 (+9.5%, need -5%..+10%), liq $46,211->$48,876 (+5.8%, need >=-5%), 5m +199% (need +50..+300), buys/sells 108/51=2.12 (need >=2)

## Exit
Breakeven stop hit (price 6.490e-05 <= stop 7.775e-05 = entry +2%, armed 19:36:19, runner after TP1) | TP1 leg: sold 50% at 9.061e-05 for $68.21 (P&L $+10.44); total trade P&L $+1.74

## Mistake
None (win +1.5%, $+1.74): Breakeven stop hit (price 6.490e-05 <= stop 7.775e-05 = entry +2%, armed 19:36:19, runner after TP1) | TP1 leg: sold 50% at 9.061e-05 for $68.21 (P&L $+10.44); total trade P&L $+1.74. stop gap: market 6.49e-05 was 16.5% below the stop 7.775e-05; filled +1.5% vs planned -10%

## Lesson
What worked: entry score 14.06, liq $46,211; 5m +173% / 1h +561%; vol1h/liq 0.86; 1h buys/sells 107/51; held 6m 06s; stop gap: market 6.49e-05 was 16.5% below the stop 7.775e-05; filled +1.5% vs planned -10%. Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x4ae7dd873753894764ee3a2d780f2196232955d39297082097c7500b8df881b0
