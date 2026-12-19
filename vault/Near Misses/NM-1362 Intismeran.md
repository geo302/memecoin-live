---
near_miss: "NM-1362"
symbol: "Intismeran"
contract: "0x7716a779baCD4C7140464A142a6a16028B203B92"
detected_at: "2026-12-17T07:10:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/64=1.28 (need >=2)"
margin_diff: -0.719
margin_diff_pct: -35.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.867
max_drawdown_pct: -1.797
chg_30m_pct: 3.867
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.81
hypothetical_outcome: "WIN"
smart_wallet_count: 39
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1362 Intismeran

Coin: [[Intismeran-77163b92]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/64=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +241% (need +50..+300), 1h +241% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $39,802 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/64=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.867%, max drawdown -1.797%, 30m change 3.867%, first touch neither, hypothetical exit F6_TIME 1.81% → WIN
