---
near_miss: "NM-3193"
symbol: "SOLC"
contract: "0x999231cD4AD1EB40b9D90F59927Af63A323B70b3"
detected_at: "2026-12-21T15:16:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/47=1.28 (need >=2)"
margin_diff: -0.723
margin_diff_pct: -36.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.239
max_drawdown_pct: 0.0
chg_30m_pct: 28.239
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.7
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3193 SOLC

Coin: [[SOLC-999270b3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/47=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,576 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/47=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.239%, max drawdown 0.0%, 30m change 28.239%, first touch TP, hypothetical exit TP 25.7% → WIN
