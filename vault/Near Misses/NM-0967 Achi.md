---
near_miss: "NM-0967"
symbol: "Achi"
contract: "0xb2B9290148cB444b41679a1d71Da3B2615978472"
detected_at: "2026-12-16T01:06:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/74=1.16 (need >=2)"
margin_diff: -0.838
margin_diff_pct: -41.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.539
max_drawdown_pct: -9.794
chg_30m_pct: 12.539
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.58
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0967 Achi

Coin: [[Achi-b2b98472]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/74=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,814 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/74=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.539%, max drawdown -9.794%, 30m change 12.539%, first touch SL, hypothetical exit STOP -11.58% → LOSS
