---
near_miss: "NM-0578"
symbol: "ADAM"
contract: "0x317692978c83BF835a00eE9F2a4CB01DBf6d63CC"
detected_at: "2026-12-13T03:53:44-05:00"
failed_check: "F1"
failed_detail: "5m +565% (need +50..+300), 1h +565% (need <= +3500)"
margin_diff: 265.0
margin_diff_pct: 88.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.682
max_drawdown_pct: -1.916
chg_30m_pct: -1.916
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.858
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0578 ADAM

Coin: [[ADAM-317663cc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +565% (need +50..+300), 1h +565% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +565% (need +50..+300), 1h +565% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $24,927 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/29=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.682%, max drawdown -1.916%, 30m change -1.916%, first touch neither, hypothetical exit F6_TIME -3.858% → LOSS
