---
near_miss: "NM-0712"
symbol: "Punch"
contract: "0x343c00467996369306f1d3100947e5c5903b6a23"
detected_at: "2026-12-14T10:02:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 844/519=1.63 (need >=2)"
margin_diff: -0.374
margin_diff_pct: -18.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.212
max_drawdown_pct: -37.561
chg_30m_pct: 10.429
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -32.408
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0712 Punch

Coin: [[Punch-343c6a23]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 844/519=1.63 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +71.13% (need +50..+300), 1h +1187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.47 (need >=0.82)
- [[Rule F3]] PASS: liq $55,951 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 844/519=1.63 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 32.212%, max drawdown -37.561%, 30m change 10.429%, first touch SL, hypothetical exit STOP -32.408% → LOSS
