---
near_miss: "NM-0560"
symbol: "GAIA"
contract: "0x8bEb71b87f265A05F8F3E70C11891e8DE0249259"
detected_at: "2026-12-13T00:51:46-05:00"
failed_check: "F1"
failed_detail: "5m +481% (need +50..+300), 1h +481% (need <= +3500)"
margin_diff: 181.0
margin_diff_pct: 60.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.072
max_drawdown_pct: 0.0
chg_30m_pct: 15.072
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.794
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0560 GAIA

Coin: [[GAIA-8beb9259]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +481% (need +50..+300), 1h +481% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +481% (need +50..+300), 1h +481% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $23,300 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/27=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.072%, max drawdown 0.0%, 30m change 15.072%, first touch neither, hypothetical exit TIME_30M 12.794% → WIN
