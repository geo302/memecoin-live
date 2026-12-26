---
near_miss: "NM-0909"
symbol: "DMR"
contract: "0x538009EB0A03693Ef26F66649EF4F92CCC8e0AA0"
detected_at: "2026-12-15T20:35:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/67=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.06
max_drawdown_pct: -3.065
chg_30m_pct: 0.06
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.921
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0909 DMR

Coin: [[DMR-53800aa0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/67=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +219% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $37,278 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/67=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.06%, max drawdown -3.065%, 30m change 0.06%, first touch neither, hypothetical exit F6_TIME -1.921% → LOSS
