---
near_miss: "NM-4585"
symbol: "HELP"
contract: "0x33192Aee5E66b08Bda7463c43A499A0E995f3B1B"
detected_at: "2026-12-25T03:34:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/65=1.29 (need >=2)"
margin_diff: -0.708
margin_diff_pct: -35.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.657
max_drawdown_pct: 0.0
chg_30m_pct: 7.657
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.525
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4585 HELP

Coin: [[HELP-33193b1b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/65=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +266% (need +50..+300), 1h +266% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $45,587 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/65=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.657%, max drawdown 0.0%, 30m change 7.657%, first touch neither, hypothetical exit F6_TIME 5.525% → WIN
