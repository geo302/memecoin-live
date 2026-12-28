---
near_miss: "NM-1547"
symbol: "ARTEX"
contract: "0xD62dBaE612c6e4e8295aF5cD5b437261070cA574"
detected_at: "2026-12-17T18:07:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/54=1.07 (need >=2)"
margin_diff: -0.926
margin_diff_pct: -46.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.551
max_drawdown_pct: 0.0
chg_30m_pct: 27.551
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.525
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1547 ARTEX

Coin: [[ARTEX-d62da574]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/54=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $32,235 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/54=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.551%, max drawdown 0.0%, 30m change 27.551%, first touch TP, hypothetical exit TP 21.525% → WIN
