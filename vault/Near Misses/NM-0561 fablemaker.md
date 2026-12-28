---
near_miss: "NM-0561"
symbol: "fablemaker"
contract: "0x704f903c81F20302A6C4E2923d4e87E15eb651C2"
detected_at: "2026-12-13T01:15:00-05:00"
failed_check: "F1"
failed_detail: "5m +554% (need +50..+300), 1h +554% (need <= +3500)"
margin_diff: 254.0
margin_diff_pct: 84.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.532
max_drawdown_pct: -16.066
chg_30m_pct: 2.532
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.728
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0561 fablemaker

Coin: [[fablemaker-704f51c2]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +554% (need +50..+300), 1h +554% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +554% (need +50..+300), 1h +554% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $24,746 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/30=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.532%, max drawdown -16.066%, 30m change 2.532%, first touch SL, hypothetical exit STOP -17.728% → LOSS
