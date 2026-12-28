---
near_miss: "NM-0743"
symbol: "WAiNK"
contract: "0x001A247f186D845Ac27A737baadeb6a265070e4D"
detected_at: "2026-12-15T06:44:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 105/80=1.31 (need >=2)"
margin_diff: -0.688
margin_diff_pct: -34.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.777
chg_30m_pct: -1.777
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.722
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0743 WAiNK

Coin: [[WAiNK-001a0e4d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 105/80=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $35,584 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 105/80=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.777%, 30m change -1.777%, first touch neither, hypothetical exit F6_TIME -3.722% → LOSS
