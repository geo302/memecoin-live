---
trade: 89
run: 2
symbol: "QDA"
name: "QDA"
contract: "0xb20000000000000000000068bF4eC1B5d2eD68e4"
pair: "0xf10a886093c1797627931d41abc50f842a1daee2aa967ac432111498e5ecdbfc"
result: "loss"
pnl_usd: -11.340478
pnl_pct: -11.258293
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 1.734e-05 <= stop 1.785e-05)"
entry_time: "2026-12-20T18:09:10-05:00"
exit_time: "2026-12-20T18:10:08.100612-05:00"
entry_price: 1.9e-05
exit_price: 1.7e-05
usd_in: 100.73
hold_time: "0m 58s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 20145.92
peak_price: 2e-05
max_drawdown_pct: -14.715609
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
# R2-T89 QDA

Coin: [[QDA-b20068e4]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -11.26% ($-11.3405)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +64.41% (need +50..+300), 1h +230% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] **PASS**: liq $20,146 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 107/47=2.28 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.527e-05->2.549e-05 (+0.9%, need -5%..+10%), liq $20,146->$20,268 (+0.6%, need >=-5%), 5m +65.85% (need +50..+300), buys/sells 111/51=2.18 (need >=2)
- [[Rule b]] **PASS**: score 14.5 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +230% 5m +64.41%, 1h buys/sells 107/47, vol1h/liq 0.95, score 14.5; smart wallets None (log only, bot group excluded; bot-router wallets None); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $100.73 (1% of $20,146 liq = $201.46, cap 5% eq $529.37, 95% cash $10,058.11; binding: 1% liq; x0.5 young pool <1h (age 7m) from $201.46); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +64.41% (need +50..+300), 1h +230% (need <= +3500); F2 PASS vol1h/liq 0.95 (need >=0.82); F3 PASS liq $20,146 (need >=$20k); F4 PASS buys/sells 107/47=2.28 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.527e-05->2.549e-05 (+0.9%, need -5%..+10%), liq $20,146->$20,268 (+0.6%, need >=-5%), 5m +65.85% (need +50..+300), buys/sells 111/51=2.18 (need >=2)

## Exit
Stop-loss hit (price 1.734e-05 <= stop 1.785e-05)

## Mistake
Loss -11.3% ($-11.34): Stop-loss hit (price 1.734e-05 <= stop 1.785e-05). stop gap: market 1.734e-05 was 2.8% below the stop 1.785e-05; filled -11.3% vs planned -10%. Entry facts: entry score 14.5, liq $20,146; 5m +64.41% / 1h +230%; vol1h/liq 0.95; 1h buys/sells 107/47; held 0m 58s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xf10a886093c1797627931d41abc50f842a1daee2aa967ac432111498e5ecdbfc
