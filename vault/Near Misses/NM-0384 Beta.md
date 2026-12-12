---
near_miss: "NM-0384"
symbol: "Beta"
contract: "0x759030Dcb1c3ad6b939c17041cF1fdF3e9aF448A"
detected_at: "2026-12-10T06:55:10-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.213
margin_diff_pct: -25.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.693
max_drawdown_pct: 0.0
chg_30m_pct: 1.129
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.874
hypothetical_outcome: "LOSS"
smart_wallet_count: 54
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0384 Beta

Coin: [[Beta-7590448a]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +260% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $22,426 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 91/43=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.693%, max drawdown 0.0%, 30m change 1.129%, first touch neither, hypothetical exit F6_TIME -0.874% → LOSS
