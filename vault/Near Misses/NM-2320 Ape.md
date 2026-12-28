---
near_miss: "NM-2320"
symbol: "Ape"
contract: "0xf2aDA4cA8052490bD34146e2FF6eb09A2f3F29F3"
detected_at: "2026-12-19T12:50:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/65=1.11 (need >=2)"
margin_diff: -0.892
margin_diff_pct: -44.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.137
max_drawdown_pct: 0.0
chg_30m_pct: 30.137
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.009
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2320 Ape

Coin: [[Ape-f2ad29f3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/65=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $36,821 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/65=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.137%, max drawdown 0.0%, 30m change 30.137%, first touch TP, hypothetical exit TP 25.009% → WIN
