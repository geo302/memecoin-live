---
near_miss: "NM-4719"
symbol: "TAPP"
contract: "0x540cc0e92a2AB94eebeAC63722995504c4f104F9"
detected_at: "2026-12-25T12:03:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/53=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.708
max_drawdown_pct: -2.26
chg_30m_pct: 26.143
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.199
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4719 TAPP

Coin: [[TAPP-540c04f9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/53=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +229% (need +50..+300), 1h +229% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $42,968 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/53=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.708%, max drawdown -2.26%, 30m change 26.143%, first touch TP, hypothetical exit TP 24.199% → WIN
