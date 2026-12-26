---
near_miss: "NM-1935"
symbol: "e/opt"
contract: "0xB947Ed141C4aaa5eaFdF0899f954Dea9E6A79861"
detected_at: "2026-12-18T18:23:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/59=1.14 (need >=2)"
margin_diff: -0.864
margin_diff_pct: -43.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.089
max_drawdown_pct: 0.0
chg_30m_pct: 32.864
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.32
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1935 eopt

Coin: [[eopt-b9479861]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/59=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,884 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/59=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.089%, max drawdown 0.0%, 30m change 32.864%, first touch TP, hypothetical exit TP 19.32% → WIN
