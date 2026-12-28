---
near_miss: "NM-1970"
symbol: "TRD"
contract: "0x28522Bc845466e790c64D6228d6304B3E940578C"
detected_at: "2026-12-18T20:15:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/52=1.71 (need >=2)"
margin_diff: -0.288
margin_diff_pct: -14.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.838
max_drawdown_pct: -5.193
chg_30m_pct: 0.838
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.159
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1970 TRD

Coin: [[TRD-2852578c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/52=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +633% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.61 (need >=0.82)
- [[Rule F3]] PASS: liq $27,185 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/52=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.838%, max drawdown -5.193%, 30m change 0.838%, first touch neither, hypothetical exit F6_TIME -1.159% → LOSS
