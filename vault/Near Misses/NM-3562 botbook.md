---
near_miss: "NM-3562"
symbol: "botbook"
contract: "0xC9A8Eae2FAb26a2Cf339be1c412093447c09145c"
detected_at: "2026-12-22T14:23:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/64=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 64.597
max_drawdown_pct: 0.0
chg_30m_pct: 64.597
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.93
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3562 botbook

Coin: [[botbook-c9a8145c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/64=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $36,630 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/64=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 64.597%, max drawdown 0.0%, 30m change 64.597%, first touch TP, hypothetical exit TP 36.93% → WIN
