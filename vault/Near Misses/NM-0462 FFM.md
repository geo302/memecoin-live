---
near_miss: "NM-0462"
symbol: "FFM"
contract: "0x52BcA784AC704Aeb6BD8dd4898cd2F4cBe442aF8"
detected_at: "2026-12-12T09:52:29-05:00"
failed_check: "F1"
failed_detail: "5m +370% (need +50..+300), 1h +370% (need <= +3500)"
margin_diff: 70.0
margin_diff_pct: 23.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.12
max_drawdown_pct: 0.0
chg_30m_pct: 29.163
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.761
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0462 FFM

Coin: [[FFM-52bc2af8]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +370% (need +50..+300), 1h +370% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +370% (need +50..+300), 1h +370% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $20,787 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/25=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.12%, max drawdown 0.0%, 30m change 29.163%, first touch TP, hypothetical exit TP 25.761% → WIN
