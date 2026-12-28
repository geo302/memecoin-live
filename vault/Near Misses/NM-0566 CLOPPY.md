---
near_miss: "NM-0566"
symbol: "CLOPPY"
contract: "0xF825eE5DA76e4801F2E1c73D6b34fd6E83f57f08"
detected_at: "2026-12-13T02:01:43-05:00"
failed_check: "F1"
failed_detail: "5m +464% (need +50..+300), 1h +464% (need <= +3500)"
margin_diff: 164.0
margin_diff_pct: 54.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 22
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0566 CLOPPY

Coin: [[CLOPPY-f8257f08]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +464% (need +50..+300), 1h +464% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +464% (need +50..+300), 1h +464% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $22,923 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 63/29=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
