---
near_miss: "NM-3045"
symbol: "MIRIN"
contract: "0x6537CF37023191062591D59dBed69Cb046D18Ea4"
detected_at: "2026-12-21T05:50:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/56=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.418
max_drawdown_pct: 0.0
chg_30m_pct: 23.675
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.499
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3045 MIRIN

Coin: [[MIRIN-65378ea4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/56=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,605 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/56=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.418%, max drawdown 0.0%, 30m change 23.675%, first touch TP, hypothetical exit TP 44.499% → WIN
