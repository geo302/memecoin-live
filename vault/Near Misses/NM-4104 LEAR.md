---
near_miss: "NM-4104"
symbol: "LEAR"
contract: "0xA0A82c72B4c8dd27Dea6130b9D72E176C62Ab92e"
detected_at: "2026-12-24T00:17:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/58=1.21 (need >=2)"
margin_diff: -0.793
margin_diff_pct: -39.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.19
max_drawdown_pct: 0.0
chg_30m_pct: 34.19
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.532
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4104 LEAR

Coin: [[LEAR-a0a8b92e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/58=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $38,872 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/58=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.19%, max drawdown 0.0%, 30m change 34.19%, first touch TP, hypothetical exit TP 31.532% → WIN
