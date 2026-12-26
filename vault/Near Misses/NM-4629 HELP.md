---
near_miss: "NM-4629"
symbol: "HELP"
contract: "0x44352E42ab657f9AE22b32f6b1C499Defa2ae2a7"
detected_at: "2026-12-25T06:17:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/62=1.32 (need >=2)"
margin_diff: -0.677
margin_diff_pct: -33.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.609
max_drawdown_pct: 0.0
chg_30m_pct: 21.609
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.201
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4629 HELP

Coin: [[HELP-4435e2a7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/62=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $43,268 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/62=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.609%, max drawdown 0.0%, 30m change 21.609%, first touch TP, hypothetical exit TP 19.201% → WIN
