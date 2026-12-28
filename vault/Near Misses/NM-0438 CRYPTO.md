---
near_miss: "NM-0438"
symbol: "CRYPTO"
contract: "0x2a2E902547fd8fcB95d696E137aCfC6211afBe46"
detected_at: "2026-12-11T19:57:54-05:00"
failed_check: "F1"
failed_detail: "5m +24.81% (need +50..+300), 1h +110% (need <= +3500)"
margin_diff: -25.19
margin_diff_pct: -50.38
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.596
max_drawdown_pct: -98.364
chg_30m_pct: -98.364
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.729
hypothetical_outcome: "LOSS"
smart_wallet_count: 3
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0438 CRYPTO

Coin: [[CRYPTO-2a2ebe46]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +24.81% (need +50..+300), 1h +110% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +24.81% (need +50..+300), 1h +110% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.22 (need >=0.82)
- [[Rule F3]] PASS: liq $21,274 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 72/33=2.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 7.596%, max drawdown -98.364%, 30m change -98.364%, first touch SL, hypothetical exit STOP -12.729% → LOSS
