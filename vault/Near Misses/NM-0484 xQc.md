---
near_miss: "NM-0484"
symbol: "xQc"
contract: "0xc15eF54A4AC926F71f644383a6b4954e7A0d17E9"
detected_at: "2026-12-12T13:52:09-05:00"
failed_check: "F1"
failed_detail: "5m +393% (need +50..+300), 1h +393% (need <= +3500)"
margin_diff: 93.0
margin_diff_pct: 31.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.599
max_drawdown_pct: 0.0
chg_30m_pct: 19.599
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.231
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0484 xQc

Coin: [[xQc-c15e17e9]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +393% (need +50..+300), 1h +393% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +393% (need +50..+300), 1h +393% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $21,077 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/24=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.599%, max drawdown 0.0%, 30m change 19.599%, first touch neither, hypothetical exit TIME_30M 17.231% → WIN
