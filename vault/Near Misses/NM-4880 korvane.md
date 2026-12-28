---
near_miss: "NM-4880"
symbol: "korvane"
contract: "0x2a27b01E0682df7c69d888d5BEd414D36e63c19d"
detected_at: "2026-12-25T22:03:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/53=1.36 (need >=2)"
margin_diff: -0.642
margin_diff_pct: -32.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.321
max_drawdown_pct: -3.867
chg_30m_pct: 2.839
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.803
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4880 korvane

Coin: [[korvane-2a27c19d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/53=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +246% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $43,925 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/53=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.321%, max drawdown -3.867%, 30m change 2.839%, first touch neither, hypothetical exit F6_TIME 0.803% → WIN
