---
trade: 112
run: 2
symbol: "Fcc reward"
name: "First choice coin reward"
contract: "0xb2000000000000000000003262e39eDe2558cb82"
pair: "0xe8df4419d90a1381179527f861098943238750a9b1d605a2629f78803ada06e4"
result: "loss"
pnl_usd: -3.820756
pnl_pct: -1.934462
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 6.596e-05 <= stop 7.507e-05 = entry +2%, armed 09:11:54)"
entry_time: "2026-12-24T09:11:29-05:00"
exit_time: "2026-12-24T09:12:21.748814-05:00"
entry_price: 7.4e-05
exit_price: 7.2e-05
usd_in: 197.51
hold_time: "0m 52s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 39502.71
peak_price: 8.5e-05
max_drawdown_pct: -22.308752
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
tags: ["trade", "run2", "loss", "exit/breakeven"]
---
# R2-T112 Fccreward

Coin: [[Fccreward-b200cb82]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -1.93% ($-3.8208)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +288% (need +50..+300), 1h +578% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] **PASS**: liq $39,503 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 88/43=2.05 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.367e-05->6.531e-05 (+2.6%, need -5%..+10%), liq $39,503->$40,128 (+1.6%, need >=-5%), 5m +185% (need +50..+300), buys/sells 89/43=2.07 (need >=2)
- [[Rule b]] **PASS**: score 13.98 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +578% 5m +288%, 1h buys/sells 88/43, vol1h/liq 0.88, score 13.98; smart wallets None (log only, bot group excluded; bot-router wallets None); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $197.51 (1% of $39,503 liq = $395.03, cap 5% eq $530.28, 95% cash $10,015.19; binding: 1% liq; x0.5 young pool <1h (age 7m) from $395.03); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +288% (need +50..+300), 1h +578% (need <= +3500); F2 PASS vol1h/liq 0.88 (need >=0.82); F3 PASS liq $39,503 (need >=$20k); F4 PASS buys/sells 88/43=2.05 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.367e-05->6.531e-05 (+2.6%, need -5%..+10%), liq $39,503->$40,128 (+1.6%, need >=-5%), 5m +185% (need +50..+300), buys/sells 89/43=2.07 (need >=2)

## Exit
Breakeven stop hit (price 6.596e-05 <= stop 7.507e-05 = entry +2%, armed 09:11:54)

## Mistake
Loss -1.9% ($-3.82): Breakeven stop hit (price 6.596e-05 <= stop 7.507e-05 = entry +2%, armed 09:11:54). stop gap: market 6.596e-05 was 12.1% below the stop 7.507e-05; filled -1.9% vs planned -10%; gave back a +15.4% peak and closed at a loss. Entry facts: entry score 13.98, liq $39,503; 5m +288% / 1h +578%; vol1h/liq 0.88; 1h buys/sells 88/43; held 0m 52s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap; trail armed at +15% with an 8% width still lost money; consider a breakeven stop once +15% is reached.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xe8df4419d90a1381179527f861098943238750a9b1d605a2629f78803ada06e4
