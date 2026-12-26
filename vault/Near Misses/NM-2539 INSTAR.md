---
near_miss: "NM-2539"
symbol: "INSTAR"
contract: "0x3BCD2BB81EB9462D149719f565b78e38f16d0AEC"
detected_at: "2026-12-20T00:30:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/86=1.12 (need >=2)"
margin_diff: -0.884
margin_diff_pct: -44.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.924
max_drawdown_pct: 0.0
chg_30m_pct: 5.924
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.827
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2539 INSTAR

Coin: [[INSTAR-3bcd0aec]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/86=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $41,114 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/86=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.924%, max drawdown 0.0%, 30m change 5.924%, first touch neither, hypothetical exit F6_TIME 3.827% → WIN
