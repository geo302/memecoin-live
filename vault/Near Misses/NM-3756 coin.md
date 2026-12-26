---
near_miss: "NM-3756"
symbol: "⏹️"
contract: "0xDA0A08dbF36d8e55Da0A0830ffa2782f486C0Aa6"
detected_at: "2026-12-23T02:19:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 50/45=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.926
max_drawdown_pct: 0.0
chg_30m_pct: 49.498
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 49.898
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3756 coin

Coin: [[coin-da0a0aa6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 50/45=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $33,121 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 50/45=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 52.926%, max drawdown 0.0%, 30m change 49.498%, first touch TP, hypothetical exit TP 49.898% → WIN
