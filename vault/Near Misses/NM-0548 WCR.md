---
near_miss: "NM-0548"
symbol: "WCR"
contract: "0xf1A0Fb2c05842246f28140513691b65B255aaCF2"
detected_at: "2026-12-12T22:51:22-05:00"
failed_check: "F1"
failed_detail: "5m +474% (need +50..+300), 1h +474% (need <= +3500)"
margin_diff: 174.0
margin_diff_pct: 58.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.625
max_drawdown_pct: 0.0
chg_30m_pct: 11.81
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.596
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0548 WCR

Coin: [[WCR-f1a0acf2]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +474% (need +50..+300), 1h +474% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +474% (need +50..+300), 1h +474% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $22,930 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/29=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.625%, max drawdown 0.0%, 30m change 11.81%, first touch neither, hypothetical exit TIME_30M 9.596% → WIN
