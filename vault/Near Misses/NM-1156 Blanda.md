---
near_miss: "NM-1156"
symbol: "Blanda"
contract: "0xbb74c41d67e45758a10bC31367511CfcD1466EAa"
detected_at: "2026-12-16T16:30:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/81=1.01 (need >=2)"
margin_diff: -0.988
margin_diff_pct: -49.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.003
max_drawdown_pct: 0.0
chg_30m_pct: 27.003
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.488
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1156 Blanda

Coin: [[Blanda-bb746eaa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/81=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $33,099 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/81=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.003%, max drawdown 0.0%, 30m change 27.003%, first touch TP, hypothetical exit TP 24.488% → WIN
