---
near_miss: "NM-0884"
symbol: "PARTY"
contract: "0x826c81671c1fF9C5cD9C1C78822a713e697F6259"
detected_at: "2026-12-15T18:32:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/58=1.14 (need >=2)"
margin_diff: -0.862
margin_diff_pct: -43.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.074
max_drawdown_pct: 0.0
chg_30m_pct: 46.074
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.176
hypothetical_outcome: "WIN"
smart_wallet_count: 12
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0884 PARTY

Coin: [[PARTY-826c6259]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/58=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $32,230 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/58=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 46.074%, max drawdown 0.0%, 30m change 46.074%, first touch TP, hypothetical exit TP 39.176% → WIN
