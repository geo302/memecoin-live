---
near_miss: "NM-1071"
symbol: "Electricia"
contract: "0xEE6b617cfa39E19d1F073941773a5B2BA5Ee819C"
detected_at: "2026-12-16T09:40:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/62=1.11 (need >=2)"
margin_diff: -0.887
margin_diff_pct: -44.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.146
max_drawdown_pct: 0.0
chg_30m_pct: 32.146
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.529
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1071 Electricia

Coin: [[Electricia-ee6b819c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/62=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +123% (need +50..+300), 1h +123% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $30,209 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/62=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.146%, max drawdown 0.0%, 30m change 32.146%, first touch TP, hypothetical exit TP 29.529% → WIN
