---
near_miss: "NM-4681"
symbol: "JELLYPAY"
contract: "0x0124DA5966169Ab487D54a73Ad93ff86A3c85867"
detected_at: "2026-12-25T09:30:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/69=1.07 (need >=2)"
margin_diff: -0.928
margin_diff_pct: -46.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.586
max_drawdown_pct: 0.0
chg_30m_pct: 21.586
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.179
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4681 JELLYPAY

Coin: [[JELLYPAY-01245867]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/69=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $41,042 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/69=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.586%, max drawdown 0.0%, 30m change 21.586%, first touch TP, hypothetical exit TP 19.179% → WIN
