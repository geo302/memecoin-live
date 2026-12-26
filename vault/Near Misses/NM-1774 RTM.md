---
near_miss: "NM-1774"
symbol: "RTM"
contract: "0x0e0A7E70b1028fB855c8BF43A3939828d1394F44"
detected_at: "2026-12-18T10:09:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/69=1.04 (need >=2)"
margin_diff: -0.957
margin_diff_pct: -47.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.5
max_drawdown_pct: 0.0
chg_30m_pct: 39.5
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.737
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1774 RTM

Coin: [[RTM-0e0a4f44]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/69=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $36,555 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/69=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.5%, max drawdown 0.0%, 30m change 39.5%, first touch TP, hypothetical exit TP 36.737% → WIN
