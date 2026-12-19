---
near_miss: "NM-0817"
symbol: "SMALLFRY"
contract: "0x4a3BAb8A5a7B0D51097D757C3bD7d451dBb07c87"
detected_at: "2026-12-15T12:50:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/79=1.10 (need >=2)"
margin_diff: -0.899
margin_diff_pct: -44.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.38
max_drawdown_pct: -5.376
chg_30m_pct: 0.38
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.608
hypothetical_outcome: "LOSS"
smart_wallet_count: 35
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0817 SMALLFRY

Coin: [[SMALLFRY-4a3b7c87]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/79=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,410 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/79=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.38%, max drawdown -5.376%, 30m change 0.38%, first touch neither, hypothetical exit F6_TIME -1.608% → LOSS
