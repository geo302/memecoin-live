---
near_miss: "NM-0196"
symbol: "Staq"
contract: "0x30fB335Cc49398d891B10D2C26877a0cE26BF777"
detected_at: "2026-12-07T13:03:51-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.195
margin_diff_pct: -23.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.528
max_drawdown_pct: 0.0
chg_30m_pct: 7.528
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.399
hypothetical_outcome: "WIN"
smart_wallet_count: 53
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0196 Staq

Coin: [[Staq-30fbf777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $20,753 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 93/43=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.528%, max drawdown 0.0%, 30m change 7.528%, first touch neither, hypothetical exit F6_TIME 5.399% → WIN
