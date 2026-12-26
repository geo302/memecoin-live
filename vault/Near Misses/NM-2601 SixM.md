---
near_miss: "NM-2601"
symbol: "SixM"
contract: "0x5889379d6704db4e868F4FBb343c971c35643C2a"
detected_at: "2026-12-20T03:32:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 98/77=1.27 (need >=2)"
margin_diff: -0.727
margin_diff_pct: -36.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.087
max_drawdown_pct: 0.0
chg_30m_pct: 1.087
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.915
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2601 SixM

Coin: [[SixM-58893c2a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 98/77=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $42,479 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 98/77=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.087%, max drawdown 0.0%, 30m change 1.087%, first touch neither, hypothetical exit F6_TIME -0.915% → LOSS
