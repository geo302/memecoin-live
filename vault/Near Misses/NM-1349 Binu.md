---
near_miss: "NM-1349"
symbol: "Binu"
contract: "0x4915acef7eCC8c558dC2ec9bbf7ad330d4fd1dbD"
detected_at: "2026-12-17T06:19:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/57=1.12 (need >=2)"
margin_diff: -0.877
margin_diff_pct: -43.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.171
max_drawdown_pct: 0.0
chg_30m_pct: 17.59
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.652
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1349 Binu

Coin: [[Binu-49151dbd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/57=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $33,980 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/57=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.171%, max drawdown 0.0%, 30m change 17.59%, first touch TP, hypothetical exit TP 24.652% → WIN
