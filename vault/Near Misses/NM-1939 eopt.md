---
near_miss: "NM-1939"
symbol: "e/opt"
contract: "0xddBe7845176c1C35FD8F63098405cee340dDAe2e"
detected_at: "2026-12-18T18:39:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/52=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.296
max_drawdown_pct: 0.0
chg_30m_pct: 49.296
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.217
hypothetical_outcome: "WIN"
smart_wallet_count: 4
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1939 eopt

Coin: [[eopt-ddbeae2e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/52=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $36,020 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/52=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 49.296%, max drawdown 0.0%, 30m change 49.296%, first touch TP, hypothetical exit TP 25.217% → WIN
