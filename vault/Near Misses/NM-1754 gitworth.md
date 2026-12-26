---
near_miss: "NM-1754"
symbol: "gitworth"
contract: "0x41e921d69bA68220606D74f7Bb88B8de62b0BD31"
detected_at: "2026-12-18T09:04:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/55=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.182
max_drawdown_pct: 0.0
chg_30m_pct: 48.182
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.98
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1754 gitworth

Coin: [[gitworth-41e9bd31]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/55=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $33,640 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/55=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.182%, max drawdown 0.0%, 30m change 48.182%, first touch TP, hypothetical exit TP 41.98% → WIN
