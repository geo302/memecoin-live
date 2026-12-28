---
near_miss: "NM-0458"
symbol: "Moe"
contract: "0x08354C14abDB1f2F7C27007826A3FA872ceA3729"
detected_at: "2026-12-12T09:21:58-05:00"
failed_check: "F1"
failed_detail: "5m +512% (need +50..+300), 1h +512% (need <= +3500)"
margin_diff: 212.0
margin_diff_pct: 70.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -4.852
chg_30m_pct: -4.852
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.737
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0458 Moe

Coin: [[Moe-08353729]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +512% (need +50..+300), 1h +512% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +512% (need +50..+300), 1h +512% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $23,672 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 63/30=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -4.852%, 30m change -4.852%, first touch neither, hypothetical exit F6_TIME -6.737% → LOSS
