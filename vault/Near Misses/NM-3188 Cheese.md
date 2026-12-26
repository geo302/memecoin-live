---
near_miss: "NM-3188"
symbol: "Cheese"
contract: "0xA5Cb7DB7dcf366c66F3597056ef9B03bE0266E01"
detected_at: "2026-12-21T14:55:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/59=1.24 (need >=2)"
margin_diff: -0.763
margin_diff_pct: -38.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.204
max_drawdown_pct: 0.0
chg_30m_pct: 25.204
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.725
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3188 Cheese

Coin: [[Cheese-a5cb6e01]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/59=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,597 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/59=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.204%, max drawdown 0.0%, 30m change 25.204%, first touch TP, hypothetical exit TP 22.725% → WIN
