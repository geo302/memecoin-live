---
near_miss: "NM-1995"
symbol: "SONIA"
contract: "0x46b8678bF260056090a7e9cbBd17880e6370D528"
detected_at: "2026-12-18T21:32:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/65=1.12 (need >=2)"
margin_diff: -0.877
margin_diff_pct: -43.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.452
max_drawdown_pct: 0.0
chg_30m_pct: 6.048
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.948
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1995 SONIA

Coin: [[SONIA-46b8d528]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/65=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,417 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/65=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.452%, max drawdown 0.0%, 30m change 6.048%, first touch neither, hypothetical exit F6_TIME 3.948% → WIN
