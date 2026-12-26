---
near_miss: "NM-2732"
symbol: "KIN3TIQ"
contract: "0x9a7ffa7B1a8523d275c2704d0c53bE8E4f0C47c4"
detected_at: "2026-12-20T10:43:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/50=1.16 (need >=2)"
margin_diff: -0.84
margin_diff_pct: -42.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 63.5
max_drawdown_pct: 0.0
chg_30m_pct: 60.917
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 60.262
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2732 KIN3TIQ

Coin: [[KIN3TIQ-9a7f47c4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/50=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +108% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $33,234 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/50=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 63.5%, max drawdown 0.0%, 30m change 60.917%, first touch TP, hypothetical exit TP 60.262% → WIN
