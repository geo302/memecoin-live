---
near_miss: "NM-1667"
symbol: "PEERSWAP"
contract: "0xCE35Ed8aB0E280d578D61357A55f042602B63cDD"
detected_at: "2026-12-18T02:54:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/68=1.06 (need >=2)"
margin_diff: -0.941
margin_diff_pct: -47.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.715
max_drawdown_pct: 0.0
chg_30m_pct: 24.715
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.245
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1667 PEERSWAP

Coin: [[PEERSWAP-ce353cdd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/68=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $35,806 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/68=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.715%, max drawdown 0.0%, 30m change 24.715%, first touch TP, hypothetical exit TP 22.245% → WIN
