---
near_miss: "NM-3808"
symbol: "HackLLM"
contract: "0xC4c5F53B28F6272aa1e75184d6c28932817Cb6a9"
detected_at: "2026-12-23T05:41:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/49=1.43 (need >=2)"
margin_diff: -0.571
margin_diff_pct: -28.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.558
max_drawdown_pct: 0.0
chg_30m_pct: 53.558
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.904
hypothetical_outcome: "WIN"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3808 HackLLM

Coin: [[HackLLM-c4c5b6a9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/49=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $37,905 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/49=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.558%, max drawdown 0.0%, 30m change 53.558%, first touch TP, hypothetical exit TP 29.904% → WIN
