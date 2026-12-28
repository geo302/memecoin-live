---
near_miss: "NM-0893"
symbol: "DMR"
contract: "0x6f54B6d0B8d8fcaC6DF041bc0b7D564Fa1f063b6"
detected_at: "2026-12-15T19:32:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/69=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.394
max_drawdown_pct: -29.515
chg_30m_pct: -29.515
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -30.911
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0893 DMR

Coin: [[DMR-6f5463b6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/69=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $37,179 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/69=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.394%, max drawdown -29.515%, 30m change -29.515%, first touch SL, hypothetical exit STOP -30.911% → LOSS
