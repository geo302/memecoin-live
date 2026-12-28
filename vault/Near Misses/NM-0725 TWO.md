---
near_miss: "NM-0725"
symbol: "TWO"
contract: "0xa6B3F2dE59FBf8ffa3cB54d58583A0e480d28ba3"
detected_at: "2026-12-15T00:10:22-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.34 (need >=0.82)"
margin_diff: -0.481
margin_diff_pct: -58.66
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 351.073
max_drawdown_pct: -13.929
chg_30m_pct: 309.345
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.633
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0725 TWO

Coin: [[TWO-a6b38ba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.34 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.34 (need >=0.82)
- [[Rule F3]] PASS: liq $29,551 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/26=2.81 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 351.073%, max drawdown -13.929%, 30m change 309.345%, first touch SL, hypothetical exit STOP -15.633% → LOSS
