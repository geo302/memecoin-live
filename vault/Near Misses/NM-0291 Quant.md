---
near_miss: "NM-0291"
symbol: "Quant"
contract: "0x50759FC6F7Fe43F3620E0a3E3b539b3eFB061777"
detected_at: "2026-12-08T12:23:48-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.216
margin_diff_pct: -26.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.994
max_drawdown_pct: 0.0
chg_30m_pct: 0.994
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.006
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0291 Quant

Coin: [[Quant-50751777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +277% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $21,929 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 95/43=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.994%, max drawdown 0.0%, 30m change 0.994%, first touch neither, hypothetical exit F6_TIME -1.006% → LOSS
