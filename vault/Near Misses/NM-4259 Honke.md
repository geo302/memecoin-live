---
near_miss: "NM-4259"
symbol: "Honke"
contract: "0x83c477b807FD0E1B77De4Fe72835D7802DA70C11"
detected_at: "2026-12-24T08:30:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/65=1.08 (need >=2)"
margin_diff: -0.923
margin_diff_pct: -46.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.672
max_drawdown_pct: 0.0
chg_30m_pct: 19.029
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.203
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4259 Honke

Coin: [[Honke-83c40c11]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/65=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $37,939 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/65=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.672%, max drawdown 0.0%, 30m change 19.029%, first touch TP, hypothetical exit TP 22.203% → WIN
