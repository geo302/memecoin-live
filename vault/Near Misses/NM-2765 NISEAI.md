---
near_miss: "NM-2765"
symbol: "NISEAI"
contract: "0x7027B63E545059D413941B032f26d3bd950F7bCD"
detected_at: "2026-12-20T12:15:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 143/121=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.994
max_drawdown_pct: 0.0
chg_30m_pct: 26.994
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.477
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2765 NISEAI

Coin: [[NISEAI-70277bcd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 143/121=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +800% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.69 (need >=0.82)
- [[Rule F3]] PASS: liq $30,287 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 143/121=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.994%, max drawdown 0.0%, 30m change 26.994%, first touch TP, hypothetical exit TP 23.477% → WIN
