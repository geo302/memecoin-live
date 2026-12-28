---
near_miss: "NM-4400"
symbol: "nam"
contract: "0xAf4e92643c91B7AeF75c6286505E035495bD0c08"
detected_at: "2026-12-24T17:00:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 54/40=1.35 (need >=2)"
margin_diff: -0.65
margin_diff_pct: -32.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.079
max_drawdown_pct: 0.0
chg_30m_pct: 58.079
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 46.157
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4400 nam

Coin: [[nam-af4e0c08]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 54/40=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $38,261 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 54/40=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 58.079%, max drawdown 0.0%, 30m change 58.079%, first touch TP, hypothetical exit TP 46.157% → WIN
