---
near_miss: "NM-0577"
symbol: "ADAM"
contract: "0x47c933d604D977449b70Ede0E334eDb67D6E87b1"
detected_at: "2026-12-13T03:40:36-05:00"
failed_check: "F1"
failed_detail: "5m +491% (need +50..+300), 1h +491% (need <= +3500)"
margin_diff: 191.0
margin_diff_pct: 63.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.362
max_drawdown_pct: 0.0
chg_30m_pct: 16.715
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.404
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0577 ADAM

Coin: [[ADAM-47c987b1]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +491% (need +50..+300), 1h +491% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +491% (need +50..+300), 1h +491% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $23,507 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/27=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.362%, max drawdown 0.0%, 30m change 16.715%, first touch neither, hypothetical exit TIME_30M 14.404% → WIN
