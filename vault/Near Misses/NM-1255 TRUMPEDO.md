---
near_miss: "NM-1255"
symbol: "TRUMPEDO"
contract: "0xA6BeCd94E6B8a5B2C8052b8A80F3F3725C5b1a6f"
detected_at: "2026-12-17T00:10:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/77=1.06 (need >=2)"
margin_diff: -0.935
margin_diff_pct: -46.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.023
max_drawdown_pct: 0.0
chg_30m_pct: 17.023
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.705
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1255 TRUMPEDO

Coin: [[TRUMPEDO-a6be1a6f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/77=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $35,461 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/77=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.023%, max drawdown 0.0%, 30m change 17.023%, first touch neither, hypothetical exit TIME_30M 14.705% → WIN
