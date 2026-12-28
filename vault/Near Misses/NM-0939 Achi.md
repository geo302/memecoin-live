---
near_miss: "NM-0939"
symbol: "Achi"
contract: "0xD75f86867278aCf8a028019aDB32E16A40E10c87"
detected_at: "2026-12-15T22:53:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/59=1.12 (need >=2)"
margin_diff: -0.881
margin_diff_pct: -44.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.108
max_drawdown_pct: -2.416
chg_30m_pct: 14.108
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.848
hypothetical_outcome: "WIN"
smart_wallet_count: 9
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0939 Achi

Coin: [[Achi-d75f0c87]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/59=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $32,905 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/59=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.108%, max drawdown -2.416%, 30m change 14.108%, first touch neither, hypothetical exit TIME_30M 11.848% → WIN
