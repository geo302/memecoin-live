---
near_miss: "NM-0481"
symbol: "Krillion"
contract: "0x139D07Bfc5Cc2363BB785614584189b8344182e7"
detected_at: "2026-12-12T13:24:38-05:00"
failed_check: "F1"
failed_detail: "5m +489% (need +50..+300), 1h +489% (need <= +3500)"
margin_diff: 189.0
margin_diff_pct: 63.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.576
max_drawdown_pct: -9.778
chg_30m_pct: 0.022
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.565
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0481 Krillion

Coin: [[Krillion-139d82e7]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +489% (need +50..+300), 1h +489% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +489% (need +50..+300), 1h +489% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $23,026 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/28=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.576%, max drawdown -9.778%, 30m change 0.022%, first touch SL, hypothetical exit STOP -11.565% → LOSS
