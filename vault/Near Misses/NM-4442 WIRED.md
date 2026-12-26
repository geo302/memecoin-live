---
near_miss: "NM-4442"
symbol: "WIRED"
contract: "0xF1e736bbCF1E3C2221A551E87433247c1455b8B1"
detected_at: "2026-12-24T19:10:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/65=1.34 (need >=2)"
margin_diff: -0.662
margin_diff_pct: -33.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.247
max_drawdown_pct: 0.0
chg_30m_pct: 25.247
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.766
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4442 WIRED

Coin: [[WIRED-f1e7b8b1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/65=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +246% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $43,593 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/65=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.247%, max drawdown 0.0%, 30m change 25.247%, first touch TP, hypothetical exit TP 22.766% → WIN
