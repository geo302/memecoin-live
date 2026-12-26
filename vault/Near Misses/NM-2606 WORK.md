---
near_miss: "NM-2606"
symbol: "WORK"
contract: "0x9B48EcdC943b546b5A8Fa09158BcFBc2201Ffd6f"
detected_at: "2026-12-20T03:47:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/79=1.08 (need >=2)"
margin_diff: -0.924
margin_diff_pct: -46.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.996
max_drawdown_pct: 0.0
chg_30m_pct: 5.996
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.897
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2606 WORK

Coin: [[WORK-9b48fd6f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/79=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $41,750 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/79=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.996%, max drawdown 0.0%, 30m change 5.996%, first touch neither, hypothetical exit F6_TIME 3.897% → WIN
