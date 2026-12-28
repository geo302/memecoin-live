---
near_miss: "NM-5155"
symbol: "UTOPIA"
contract: "0x6e4752C6767782D0dcDA72e9ad74b8fc6366157d"
detected_at: "2026-12-26T13:42:53-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.43 (need >=0.82)"
margin_diff: -0.389
margin_diff_pct: -47.44
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 97.35
max_drawdown_pct: 0.0
chg_30m_pct: 97.35
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.247
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5155 UTOPIA

Coin: [[UTOPIA-6e47157d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.43 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.43 (need >=0.82)
- [[Rule F3]] PASS: liq $34,973 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/19=2.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 97.35%, max drawdown 0.0%, 30m change 97.35%, first touch TP, hypothetical exit TP 32.247% → WIN
