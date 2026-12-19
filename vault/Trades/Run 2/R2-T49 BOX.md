---
trade: 49
run: 2
symbol: "BOX"
name: "Gifted Stock"
contract: "0xD97aa2D0BcEe6a5461552E50bF5f1fd12a72B0C5"
pair: "0x7b396ddad1d70ce7cd3f73217e56b3203013d5298cc60d2b8d4a774439bb350c"
result: "win"
pnl_usd: 32.81822
pnl_pct: 18.715837
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.156e-04; price 9.179e-05) | TP1 leg: sold 50% at 9.396e-05 for $105.82 (P&L $+18.15); total trade P&L $+32.82"
entry_time: "2026-12-10T16:19:41-05:00"
exit_time: "2026-12-10T16:21:49.480039-05:00"
entry_price: 7.7e-05
exit_price: 9e-05
usd_in: 175.35
hold_time: "2m 08s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 35070.79
peak_price: 0.000116
max_drawdown_pct: -20.569505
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
smart_wallet_count: 0
smart_wallets: []
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T49 BOX

Coin: [[BOX-d97ab0c5]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +18.72% ($+32.8182)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +61.02% (need +50..+300), 1h +533% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.63 (need >=0.82)
- [[Rule F3]] **PASS**: liq $35,071 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 292/116=2.52 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.971e-05->8.221e-05 (+3.1%, need -5%..+10%), liq $35,071->$35,645 (+1.6%, need >=-5%), 5m +66.06% (need +50..+300), buys/sells 298/117=2.55 (need >=2)
- [[Rule b]] **PASS**: score 15.67 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 0 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +533% 5m +61.02%, 1h buys/sells 292/116, vol1h/liq 1.63, score 15.67; smart wallets 0 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $175.35 (1% of $35,071 liq = $350.71, cap 5% eq $533.62, 95% cash $10,138.80; binding: 1% liq; x0.5 young pool <1h (age 6m) from $350.71); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +61.02% (need +50..+300), 1h +533% (need <= +3500); F2 PASS vol1h/liq 1.63 (need >=0.82); F3 PASS liq $35,071 (need >=$20k); F4 PASS buys/sells 292/116=2.52 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.971e-05->8.221e-05 (+3.1%, need -5%..+10%), liq $35,071->$35,645 (+1.6%, need >=-5%), 5m +66.06% (need +50..+300), buys/sells 298/117=2.55 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.156e-04; price 9.179e-05) | TP1 leg: sold 50% at 9.396e-05 for $105.82 (P&L $+18.15); total trade P&L $+32.82

## Mistake
None (win +18.7%, $+32.82): Trailing stop hit (runner 15% below peak 1.156e-04; price 9.179e-05) | TP1 leg: sold 50% at 9.396e-05 for $105.82 (P&L $+18.15); total trade P&L $+32.82. trail exit -20.6% from peak 0.0001156 (peak +50.4% vs entry)

## Lesson
What worked: entry score 15.67, liq $35,071; 5m +61.02% / 1h +533%; vol1h/liq 1.63; 1h buys/sells 292/116; held 2m 08s; trail exit -20.6% from peak 0.0001156 (peak +50.4% vs entry). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x7b396ddad1d70ce7cd3f73217e56b3203013d5298cc60d2b8d4a774439bb350c
