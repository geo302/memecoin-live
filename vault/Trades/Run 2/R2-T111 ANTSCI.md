---
trade: 111
run: 2
symbol: "ANTSCI"
name: "AntScience"
contract: "0xB200000000000000000000fa1249C22914BbD3be"
pair: "0x1dbda26360b78f22a1d2186ee5252752cf5fe7d0b4f6bd7e95c8223ebcdf682a"
result: "win"
pnl_usd: 10.970265
pnl_pct: 9.332424
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 6.741e-05 <= stop 6.932e-05 = entry +2%, armed 09:09:41, runner after TP1) | TP1 leg: sold 50% at 8.154e-05 for $70.36 (P&L $+11.58); total trade P&L $+10.97"
entry_time: "2026-12-24T09:07:16-05:00"
exit_time: "2026-12-24T09:11:23.913862-05:00"
entry_price: 6.8e-05
exit_price: 6.7e-05
usd_in: 117.55
hold_time: "4m 07s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 47018.94
peak_price: 8.3e-05
max_drawdown_pct: -18.977105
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
smart_wallets: ["0x4d2554659fa2ef60e084e7f0c0d6bc00fab01bb6", "0x7ede547ecc261530d2544f4d0f11e553e4761f38", "0x0a9e06daa1e3c35405f526a2af2fda60971f0a64", "0x8d054c62f000c5e72d685640e565d1438a305900", "0x11f1fdc1d6c09ea16832ea05c4048ad8102379d6", "0x5e42e67fa9701032471553624c9bdd62c6603e4a", "0x1879c8c65138b839b416738311ce298349922f7c", "0xedd6e782437d04a6fe365eb7c6e5cad4a4b1dec4", "0x9d634a4521ea2f734522b23ba3f6a1c266d9dfd7", "0x8def5c158f95abb65f1594f3a7e4d7c4ed744475", "0x75a6140c94b2d587e0483b83255e099766c7fa46", "0xafca502bd4fe8c7fdd2a9a742c9aff5c5133c516", "0xb2ce94fb0a058a886547f153810c89b6867b1d3b", "0xc4fc9bc1576c82fe94909b758da70cd005a014e9", "0x7e18239d15157174b99c6d162e5ed6fb9d598761", "0x6ea656ef48ccf08b3794890b7430584baa6778c2", "0xc3ade44fdf0c04b8f1aec9554344d30ec2dbaf07", "0x8b8dc1286a02dbc455e4ff7835f9470c889ef16a", "0x2f460bf5567bb0bcc4aad312eb6bdcb07bfd88b5", "0x92604ea72ccf519a2201d4fef65690fd9fb459b6", "0x0feb75095c3ca3f7a184d491c74dbec362104db6", "0x09ba02f5c4cc1cb8f5f9d9f9ff480f22354c2ad2", "0xda9f5ee6bfe7a59b0eebbecbde52496d2382b56c", "0x4b2122940eb2a744915aff4d62b670c5436d790a", "0x5763a1b6064f742944aabc9ae1d3d1979bbae16e", "0xe75779c07d70e3555a504ab738aa5af493536402", "0x538b9e703c1f2860aaed415efe4f603f4f5da935", "0x0de3405b26e901a92db12ef199c3d3dce77377e4", "0x77ea7221ae62cd7d6be71b5ddaa7b7a5e175ae77", "0xfd377d908dc151a1d44909d1ae9bb2f2b48f173d"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "win", "exit/breakeven"]
---
# R2-T111 ANTSCI

Coin: [[ANTSCI-b200d3be]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +9.33% ($+10.9703)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +119% (need +50..+300), 1h +525% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] **PASS**: liq $47,019 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 104/46=2.26 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.354e-05->7.297e-05 (-0.8%, need -5%..+10%), liq $47,019->$46,788 (-0.5%, need >=-5%), 5m +56.49% (need +50..+300), buys/sells 106/47=2.26 (need >=2)
- [[Rule b]] **PASS**: score 14.37 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 30 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +525% 5m +119%, 1h buys/sells 104/46, vol1h/liq 0.85, score 14.37; smart wallets 30 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $235.09 (1% of $47,019 liq = $470.19, cap 5% eq $529.48, 95% cash $10,060.03; binding: 1% liq; x0.5 young pool <1h (age 8m) from $470.19); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +119% (need +50..+300), 1h +525% (need <= +3500); F2 PASS vol1h/liq 0.85 (need >=0.82); F3 PASS liq $47,019 (need >=$20k); F4 PASS buys/sells 104/46=2.26 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.354e-05->7.297e-05 (-0.8%, need -5%..+10%), liq $47,019->$46,788 (-0.5%, need >=-5%), 5m +56.49% (need +50..+300), buys/sells 106/47=2.26 (need >=2)

## Exit
Breakeven stop hit (price 6.741e-05 <= stop 6.932e-05 = entry +2%, armed 09:09:41, runner after TP1) | TP1 leg: sold 50% at 8.154e-05 for $70.36 (P&L $+11.58); total trade P&L $+10.97

## Mistake
None (win +9.3%, $+10.97): Breakeven stop hit (price 6.741e-05 <= stop 6.932e-05 = entry +2%, armed 09:09:41, runner after TP1) | TP1 leg: sold 50% at 8.154e-05 for $70.36 (P&L $+11.58); total trade P&L $+10.97. stop gap: market 6.741e-05 was 2.8% below the stop 6.932e-05; filled +9.3% vs planned -10%

## Lesson
What worked: entry score 14.37, liq $47,019; 5m +119% / 1h +525%; vol1h/liq 0.85; 1h buys/sells 104/46; held 4m 07s; stop gap: market 6.741e-05 was 2.8% below the stop 6.932e-05; filled +9.3% vs planned -10%. Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x1dbda26360b78f22a1d2186ee5252752cf5fe7d0b4f6bd7e95c8223ebcdf682a
