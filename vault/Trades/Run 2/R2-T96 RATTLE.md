---
trade: 96
run: 2
symbol: "RATTLE"
name: "OpenRattle"
contract: "0xb20000000000000000000025e9584ed094352f03"
pair: "0x62a13d03161f8d34cd9875b1512e32faa9e77eb0af00df5bf55aa5acd4ccc15f"
result: "loss"
pnl_usd: -36.813799
pnl_pct: -14.385447
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 8.809e-05 <= stop 9.495e-05)"
entry_time: "2026-12-21T15:07:54-05:00"
exit_time: "2026-12-21T15:08:38.163570-05:00"
entry_price: 0.000102
exit_price: 8.7e-05
usd_in: 255.91
hold_time: "0m 44s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 51181.65
peak_price: 0.000107
max_drawdown_pct: -17.668194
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
smart_wallet_count: null
smart_wallets: []
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T96 RATTLE

Coin: [[RATTLE-b2002f03]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -14.39% ($-36.8138)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +136% (need +50..+300), 1h +784% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] **PASS**: liq $51,182 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 95/47=2.02 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 9.151e-05->9.319e-05 (+1.8%, need -5%..+10%), liq $51,182->$51,743 (+1.1%, need >=-5%), 5m +141% (need +50..+300), buys/sells 97/47=2.06 (need >=2)
- [[Rule b]] **PASS**: score 14.0 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +784% 5m +136%, 1h buys/sells 95/47, vol1h/liq 0.95, score 14.0; smart wallets None (log only, bot group excluded; bot-router wallets None); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $255.91 (1% of $51,182 liq = $511.82, cap 5% eq $529.61, 95% cash $10,062.53; binding: 1% liq; x0.5 young pool <1h (age 7m) from $511.82); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +136% (need +50..+300), 1h +784% (need <= +3500); F2 PASS vol1h/liq 0.95 (need >=0.82); F3 PASS liq $51,182 (need >=$20k); F4 PASS buys/sells 95/47=2.02 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 9.151e-05->9.319e-05 (+1.8%, need -5%..+10%), liq $51,182->$51,743 (+1.1%, need >=-5%), 5m +141% (need +50..+300), buys/sells 97/47=2.06 (need >=2)

## Exit
Stop-loss hit (price 8.809e-05 <= stop 9.495e-05)

## Mistake
Loss -14.4% ($-36.81): Stop-loss hit (price 8.809e-05 <= stop 9.495e-05). stop gap: market 8.809e-05 was 7.2% below the stop 9.495e-05; filled -14.4% vs planned -10%. Entry facts: entry score 14.0, liq $51,182; 5m +136% / 1h +784%; vol1h/liq 0.95; 1h buys/sells 95/47; held 0m 44s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x62a13d03161f8d34cd9875b1512e32faa9e77eb0af00df5bf55aa5acd4ccc15f
