---
near_miss: "NM-2424"
symbol: "OSTR"
contract: "0x858bc6c5071adddb647a2ad026AfB937008e6991"
detected_at: "2026-12-19T18:24:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 114/83=1.37 (need >=2)"
margin_diff: -0.627
margin_diff_pct: -31.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.594
max_drawdown_pct: 0.0
chg_30m_pct: 29.594
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.382
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2424 OSTR

Coin: [[OSTR-858b6991]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 114/83=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +261% (need +50..+300), 1h +588% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.68 (need >=0.82)
- [[Rule F3]] PASS: liq $26,605 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 114/83=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 29.594%, max drawdown 0.0%, 30m change 29.594%, first touch TP, hypothetical exit TP 25.382% → WIN
