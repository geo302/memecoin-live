---
trade: 72
run: 2
symbol: "ENERGY"
name: "Energy coin"
contract: "0x1177CB98a6113cC253292aa4f4a5A3fde29309D1"
pair: "0x9d103f3da25a05c8c6bef24be6b4b7588eebacdb6e8e66c454d46894178b4731"
result: "win"
pnl_usd: 8.575076
pnl_pct: 5.478232
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 4.890e-05 <= stop 6.175e-05 = entry +2%, armed 01:22:22, runner after TP1) | TP1 leg: sold 50% at 7.827e-05 for $100.72 (P&L $+22.45); total trade P&L $+8.58"
entry_time: "2026-12-15T01:21:25-05:00"
exit_time: "2026-12-15T01:23:08.189605-05:00"
entry_price: 6.1e-05
exit_price: 5e-05
usd_in: 156.53
hold_time: "1m 43s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 31305.04
peak_price: 7.8e-05
max_drawdown_pct: -37.531112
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
smart_wallets: ["0x5ebfb4019b0aadfae211ba2e804af487c8305aaf", "0x757c2718ec8a0cccbe0c34e5b69ef25d9c00bf95", "0x00307064ed27da59791a1a63ff3f3515bf4d84bd", "0x2cdb2119a0aebdbc23b07f5d056d61ebd16c1d4a", "0x1d6c55af559629b8588dbd2e450fc73041a7de23", "0x488cbc94885ee59da247100f9b55d415274de7a5", "0xde997233bbd685be8907479c1081733ca1c0f25c", "0xf365a74cad47fd0fa1c9a783c1d15b9274d29792", "0x84da31bac82feb5dc850584c0a5708e242f9e1fa", "0xd3dfb4913a793ad43e0092ff8a68e054f79a44f0", "0xe18da88cb5e000750c11050b24cd4a700a2ae072", "0x05e74bdcf2928bb7eddb616acc70ba03fd4b42ad", "0xc98210e28ef07b3b48e2cd5f670e8198b4dccee7", "0x063ac9dacbd8e12978d85e0b4cecaa6cd0a9cf53", "0xb504061ced235f02596fd5bff1e2075ca09772e3", "0x1851c20a4dd4815dd584b75ad959bf1061cceb95", "0x8faa54568b6235f19251cf7b2e8dd0aa7dfe4b3c", "0x9e3d4dab1f23b133be8f27cbfb311176cfa71441", "0x9d9d2bf6a3aa93bb08d2b427c2bf3fb1f9bed829", "0x388aa9c43cfbee6aeb28d9dbc8d8fb80dd4a1a7a", "0xe663b68f0a2203255057e6b393c4cab29ba09294", "0x4f5b88c202a187a755f8fa9a5aac2840af93ff0f", "0xc8d42cf03df9b80698e65edf4acf65128738eca3"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/breakeven"]
---
# R2-T72 ENERGY

Coin: [[ENERGY-117709d1]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +5.48% ($+8.5751)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +127% (need +50..+300), 1h +1017% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] **PASS**: liq $31,305 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 92/40=2.30 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.142e-05->6.244e-05 (+1.7%, need -5%..+10%), liq $31,305->$31,628 (+1.0%, need >=-5%), 5m +51.2% (need +50..+300), buys/sells 93/40=2.33 (need >=2)
- [[Rule b]] **PASS**: score 14.71 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 23 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +1017% 5m +127%, 1h buys/sells 92/40, vol1h/liq 1.11, score 14.71; smart wallets 23 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $156.53 (1% of $31,305 liq = $313.05, cap 5% eq $532.59, 95% cash $10,119.19; binding: 1% liq; x0.5 young pool <1h (age 7m) from $313.05); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +127% (need +50..+300), 1h +1017% (need <= +3500); F2 PASS vol1h/liq 1.11 (need >=0.82); F3 PASS liq $31,305 (need >=$20k); F4 PASS buys/sells 92/40=2.30 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.142e-05->6.244e-05 (+1.7%, need -5%..+10%), liq $31,305->$31,628 (+1.0%, need >=-5%), 5m +51.2% (need +50..+300), buys/sells 93/40=2.33 (need >=2)

## Exit
Breakeven stop hit (price 4.890e-05 <= stop 6.175e-05 = entry +2%, armed 01:22:22, runner after TP1) | TP1 leg: sold 50% at 7.827e-05 for $100.72 (P&L $+22.45); total trade P&L $+8.58

## Mistake
None (win +5.5%, $+8.58): Breakeven stop hit (price 4.890e-05 <= stop 6.175e-05 = entry +2%, armed 01:22:22, runner after TP1) | TP1 leg: sold 50% at 7.827e-05 for $100.72 (P&L $+22.45); total trade P&L $+8.58. stop gap: market 4.89e-05 was 20.8% below the stop 6.175e-05; filled +5.5% vs planned -10%; re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #59 closed 4259 min earlier (win)

## Lesson
What worked: entry score 14.71, liq $31,305; 5m +127% / 1h +1017%; vol1h/liq 1.11; 1h buys/sells 92/40; held 1m 43s; stop gap: market 4.89e-05 was 20.8% below the stop 6.175e-05; filled +5.5% vs planned -10%; re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #59 closed 4259 min earlier (win). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x9d103f3da25a05c8c6bef24be6b4b7588eebacdb6e8e66c454d46894178b4731
