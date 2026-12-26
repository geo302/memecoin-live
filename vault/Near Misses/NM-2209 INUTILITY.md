---
near_miss: "NM-2209"
symbol: "INUTILITY"
contract: "0x812585E08C30C0A24D90Db99dA6AE3C92408B336"
detected_at: "2026-12-19T07:43:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/55=1.24 (need >=2)"
margin_diff: -0.764
margin_diff_pct: -38.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.647
max_drawdown_pct: 0.0
chg_30m_pct: 53.647
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.127
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2209 INUTILITY

Coin: [[INUTILITY-8125b336]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/55=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $36,567 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/55=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.647%, max drawdown 0.0%, 30m change 53.647%, first touch TP, hypothetical exit TP 28.127% → WIN
