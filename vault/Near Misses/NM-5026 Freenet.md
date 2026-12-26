---
near_miss: "NM-5026"
symbol: "Freenet"
contract: "0x4BA6A9a8c1A52Bc05b98Fc05c55bF8aF05E3faeD"
detected_at: "2026-12-26T05:50:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/80=1.16 (need >=2)"
margin_diff: -0.837
margin_diff_pct: -41.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.596
max_drawdown_pct: 0.0
chg_30m_pct: 33.596
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.95
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5026 Freenet

Coin: [[Freenet-4ba6faed]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/80=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.17 (need >=0.82)
- [[Rule F3]] PASS: liq $40,953 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/80=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.596%, max drawdown 0.0%, 30m change 33.596%, first touch TP, hypothetical exit TP 30.95% → WIN
