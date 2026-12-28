---
trade: 78
run: 2
symbol: "Sorkincoin"
name: "Sorkin Coin"
contract: "0xDAa4587DfBAcC6B89C5e5917b88436AA158B12AD"
pair: "0x45f4419855cedab8f801b46045666e12a41c7507e20933a630ad190598e6502e"
result: "loss"
pnl_usd: -17.814237
pnl_pct: -9.194919
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 7.381e-05 <= stop 7.495e-05)"
entry_time: "2026-12-16T13:54:53-05:00"
exit_time: "2026-12-16T13:56:41.612624-05:00"
entry_price: 8.1e-05
exit_price: 7.3e-05
usd_in: 193.74
hold_time: "1m 48s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 38746.87
peak_price: 8.2e-05
max_drawdown_pct: -9.618716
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
smart_wallet_count: 6
smart_wallets: ["0x4b980788e7a95a917ff42119a9e7b256294f009e", "0xa630f85ff21fa0903072e476ba789e6a482688ee", "0x03c9dc972bd01895b501c3713fd16286934c7c5e", "0x1c86098c358b50be4d50c1f36dd2be2b4ee01207", "0x6bdef6c145586a0703f39840ac17593939f9f5c6", "0x8226676af9e66cd969c9d8f487566a84fad58f9b"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T78 Sorkincoin

Coin: [[Sorkincoin-daa412ad]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -9.19% ($-17.8142)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +192% (need +50..+300), 1h +1056% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] **PASS**: liq $38,747 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 241/42=5.74 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.707e-05->7.903e-05 (+2.5%, need -5%..+10%), liq $38,747->$39,398 (+1.7%, need >=-5%), 5m +199% (need +50..+300), buys/sells 248/47=5.28 (need >=2)
- [[Rule b]] **PASS**: score 20.24 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 6 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +1056% 5m +192%, 1h buys/sells 241/42, vol1h/liq 1.24, score 20.24; smart wallets 6 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $193.74 (1% of $38,747 liq = $387.47, cap 5% eq $536.42, 95% cash $10,192.07; binding: 1% liq; x0.5 young pool <1h (age 5m) from $387.47); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +192% (need +50..+300), 1h +1056% (need <= +3500); F2 PASS vol1h/liq 1.24 (need >=0.82); F3 PASS liq $38,747 (need >=$20k); F4 PASS buys/sells 241/42=5.74 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.707e-05->7.903e-05 (+2.5%, need -5%..+10%), liq $38,747->$39,398 (+1.7%, need >=-5%), 5m +199% (need +50..+300), buys/sells 248/47=5.28 (need >=2)

## Exit
Stop-loss hit (price 7.381e-05 <= stop 7.495e-05)

## Mistake
Loss -9.2% ($-17.81): Stop-loss hit (price 7.381e-05 <= stop 7.495e-05). stop gap: market 7.381e-05 was 1.5% below the stop 7.495e-05; filled -9.2% vs planned -10%. Entry facts: entry score 20.24, liq $38,747; 5m +192% / 1h +1056%; vol1h/liq 1.24; 1h buys/sells 241/42; held 1m 48s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x45f4419855cedab8f801b46045666e12a41c7507e20933a630ad190598e6502e
