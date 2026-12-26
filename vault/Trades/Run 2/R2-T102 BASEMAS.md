---
trade: 102
run: 2
symbol: "BASEMAS"
name: "Basemas"
contract: "0xb20000000000000000000007bF17272ef67f5a40"
pair: "0xbe043c76441f9d3016d8d580630b48bd4497c0c7acc7d57f936c80db16f03a53"
result: "loss"
pnl_usd: -17.403697
pnl_pct: -12.975246
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 3.549e-05 <= stop 3.573e-05)"
entry_time: "2026-12-22T03:32:55-05:00"
exit_time: "2026-12-22T03:33:49.690494-05:00"
entry_price: 3.8e-05
exit_price: 3.3e-05
usd_in: 134.13
hold_time: "0m 54s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 26826.02
peak_price: 3.9e-05
max_drawdown_pct: -10.012766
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
smart_wallets: ["0x67337a62e42f0e021323d4feeec22ddf431aa8ae", "0x11e93069d9046cdb9b963eb555cfba6b1f5b62cb", "0x8e04c39d356aecd647dc72b709b1174a6fb02eef", "0xe0c640b945735bf7a9ecc8711192a911b1e51e55", "0x00cbb21459af8112b8010911feee5521243ab97b", "0x02bd7b653e0cf270336f35e0c34396759cb74e08", "0x4a385f1bf12a6ad086c9f4fc32fe4be3819e81da", "0x93c4fa0c15de40f9a6c2712f2e6b6200d8fd0f01", "0xda2818f6d8e8ecec3551c68275d93a1ec430c508", "0xdeb594c3fd33d25ddb42e2c05d30a63a1dbf825b", "0x53a251fe28d42d393890c2fb972b39cbf3c45d63", "0xc6b6b8ccd3b16e0ce3b2375a240d2058429d3616", "0x329ca263df30c3e506c39081403ec95d5942ece8", "0x7f7c73aad4d210ec65bccb341df090cd63d49aaa", "0xb38d6a17c6db82abec1795e64875a6e8cd86d145", "0xafa54e6945803ec0025bb5adf7dea1e50c32bb41", "0xce628e9ed04981ce3edc40b9182b23c621ace777", "0x01fe004d770b24ebfe771e37090addf75183b065", "0x5de84f4ae163742778a9fbbecfab8feeb80bf193", "0x440b12f139443ed9a6fb11b37e92884923df2858", "0x1c40fdd87106481d4724d96a1a7381e565cae111", "0x5c15a4a3e3c700f1d96f03246a0003eafa8cfe57", "0x7a69bb1292557ed8cb63718ee4ddf8997c73bc51", "0xac77dcdf6562acfe1ba121aa645878b7d2821244", "0x98c43da65205b7c53a857d79f3d1f6fbc0b76fa5", "0xb554739ad21b0f7bc3f0eedc5453e84a2a88d81c", "0xe950337f36e45c316c53c69a5f285487b54f0bad", "0xc722233a2b196482da698d751c870f32c65213bc", "0xfc3f03ff95fa11061ef57e4c2161eae4425f9637", "0x85d9efd5635f848c17ab24749b7b8909bd0c676f"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T102 BASEMAS

Coin: [[BASEMAS-b2005a40]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -12.98% ($-17.4037)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +56.67% (need +50..+300), 1h +454% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] **PASS**: liq $26,826 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 288/121=2.38 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 3.996e-05->3.958e-05 (-1.0%, need -5%..+10%), liq $26,826->$26,658 (-0.6%, need >=-5%), 5m +59.46% (need +50..+300), buys/sells 300/124=2.42 (need >=2)
- [[Rule b]] **PASS**: score 14.9 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 30 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +454% 5m +56.67%, 1h buys/sells 288/121, vol1h/liq 1.14, score 14.9; smart wallets 30 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $134.13 (1% of $26,826 liq = $268.26, cap 5% eq $527.65, 95% cash $9,866.54; binding: 1% liq; x0.5 young pool <1h (age 24m) from $268.26); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +56.67% (need +50..+300), 1h +454% (need <= +3500); F2 PASS vol1h/liq 1.14 (need >=0.82); F3 PASS liq $26,826 (need >=$20k); F4 PASS buys/sells 288/121=2.38 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 3.996e-05->3.958e-05 (-1.0%, need -5%..+10%), liq $26,826->$26,658 (-0.6%, need >=-5%), 5m +59.46% (need +50..+300), buys/sells 300/124=2.42 (need >=2)

## Exit
Stop-loss hit (price 3.549e-05 <= stop 3.573e-05)

## Mistake
Loss -13.0% ($-17.40): Stop-loss hit (price 3.549e-05 <= stop 3.573e-05). stop gap: market 3.549e-05 was 0.7% below the stop 3.573e-05; filled -13.0% vs planned -10%. Entry facts: entry score 14.9, liq $26,826; 5m +56.67% / 1h +454%; vol1h/liq 1.14; 1h buys/sells 288/121; held 0m 54s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xbe043c76441f9d3016d8d580630b48bd4497c0c7acc7d57f936c80db16f03a53
