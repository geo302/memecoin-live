---
near_miss: "NM-5174"
symbol: "UBERDRIVER"
contract: "0x453D2A862b2f4A20265cDa8423808DC6aceAE7aB"
detected_at: "2026-12-26T14:26:41-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.71 (need >=0.82)"
margin_diff: -0.106
margin_diff_pct: -12.93
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.818
max_drawdown_pct: 0.0
chg_30m_pct: 57.818
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 48.387
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5174 UBERDRIVER

Coin: [[UBERDRIVER-453de7ab]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.71 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +107% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.71 (need >=0.82)
- [[Rule F3]] PASS: liq $34,155 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 74/32=2.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 57.818%, max drawdown 0.0%, 30m change 57.818%, first touch TP, hypothetical exit TP 48.387% → WIN
