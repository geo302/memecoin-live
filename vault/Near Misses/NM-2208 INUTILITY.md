---
near_miss: "NM-2208"
symbol: "INUTILITY"
contract: "0xa8B2B3c82E69CAfb99423b130a21b026C590aa24"
detected_at: "2026-12-19T07:40:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/70=1.13 (need >=2)"
margin_diff: -0.871
margin_diff_pct: -43.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.146
max_drawdown_pct: 0.0
chg_30m_pct: 34.146
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.968
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2208 INUTILITY

Coin: [[INUTILITY-a8b2aa24]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/70=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $39,732 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/70=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.146%, max drawdown 0.0%, 30m change 34.146%, first touch TP, hypothetical exit TP 23.968% → WIN
