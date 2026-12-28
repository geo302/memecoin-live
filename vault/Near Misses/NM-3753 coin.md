---
near_miss: "NM-3753"
symbol: "⏹️"
contract: "0xcad0946a0D0Abb094A4969dda3B686F77Ffc7c85"
detected_at: "2026-12-23T02:12:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/46=1.30 (need >=2)"
margin_diff: -0.696
margin_diff_pct: -34.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 65.695
max_drawdown_pct: 0.0
chg_30m_pct: 65.695
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.55
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3753 coin

Coin: [[coin-cad07c85]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/46=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $36,793 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/46=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 65.695%, max drawdown 0.0%, 30m change 65.695%, first touch TP, hypothetical exit TP 40.55% → WIN
