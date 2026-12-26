---
near_miss: "NM-2155"
symbol: "FINNBAGS"
contract: "0xaacA78bf1afC1794c77ACBAE67Fd1142edC0a575"
detected_at: "2026-12-19T05:10:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/66=1.09 (need >=2)"
margin_diff: -0.909
margin_diff_pct: -45.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.743
max_drawdown_pct: 0.0
chg_30m_pct: 34.743
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.567
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2155 FINNBAGS

Coin: [[FINNBAGS-aacaa575]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/66=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $38,064 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/66=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.743%, max drawdown 0.0%, 30m change 34.743%, first touch TP, hypothetical exit TP 28.567% → WIN
