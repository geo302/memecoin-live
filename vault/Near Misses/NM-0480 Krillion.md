---
near_miss: "NM-0480"
symbol: "Krillion"
contract: "0xBBC71A6Ec215e7c963a36373Abbe000E2626e56E"
detected_at: "2026-12-12T13:20:23-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.72 (need >=0.82)"
margin_diff: -0.097
margin_diff_pct: -11.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0480 Krillion

Coin: [[Krillion-bbc7e56e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.72 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +469% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.72 (need >=0.82)
- [[Rule F3]] PASS: liq $22,670 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/24=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
