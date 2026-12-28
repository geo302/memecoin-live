---
near_miss: "NM-0261"
symbol: "你好"
contract: "0xEC614581e6C5F8cD2a1215A40D96e410cde87801"
detected_at: "2026-12-08T05:23:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 633/487=1.30 (need >=2)"
margin_diff: -0.7
margin_diff_pct: -35.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 82.827
max_drawdown_pct: -14.612
chg_30m_pct: 1.775
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.116
hypothetical_outcome: "WIN"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0261 coin

Coin: [[coin-ec617801]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 633/487=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.78% (need +50..+300), 1h +910% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.41 (need >=0.82)
- [[Rule F3]] PASS: liq $26,686 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 633/487=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 82.827%, max drawdown -14.612%, 30m change 1.775%, first touch TP, hypothetical exit TP 35.116% → WIN
