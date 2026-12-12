---
near_miss: "NM-0290"
symbol: "Quant"
contract: "0xEb77B2c973739399bdB42C985EAB4F0e99311777"
detected_at: "2026-12-08T12:13:26-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.21
margin_diff_pct: -25.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.646
max_drawdown_pct: 0.0
chg_30m_pct: 7.646
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.515
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0290 Quant

Coin: [[Quant-eb771777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +91.74% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,369 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/43=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.646%, max drawdown 0.0%, 30m change 7.646%, first touch neither, hypothetical exit F6_TIME 5.515% → WIN
