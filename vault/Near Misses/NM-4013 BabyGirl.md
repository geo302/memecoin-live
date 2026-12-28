---
near_miss: "NM-4013"
symbol: "Baby Girl"
contract: "0x2C6797be3306e49e3179C3CCc82341E880bFe2eF"
detected_at: "2026-12-23T18:44:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/73=1.11 (need >=2)"
margin_diff: -0.89
margin_diff_pct: -44.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.453
max_drawdown_pct: 0.0
chg_30m_pct: 9.941
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 7.764
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4013 BabyGirl

Coin: [[BabyGirl-2c67e2ef]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/73=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $41,176 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/73=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.453%, max drawdown 0.0%, 30m change 9.941%, first touch neither, hypothetical exit TIME_30M 7.764% → WIN
