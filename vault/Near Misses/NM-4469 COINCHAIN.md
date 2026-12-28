---
near_miss: "NM-4469"
symbol: "COINCHAIN"
contract: "0x910A2a47C32da2cde558D5F0b307F3E3bD4fe407"
detected_at: "2026-12-24T20:46:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/50=1.38 (need >=2)"
margin_diff: -0.62
margin_diff_pct: -31.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.353
max_drawdown_pct: 0.0
chg_30m_pct: 5.98
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.881
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4469 COINCHAIN

Coin: [[COINCHAIN-910ae407]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/50=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +219% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $42,017 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/50=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.353%, max drawdown 0.0%, 30m change 5.98%, first touch neither, hypothetical exit F6_TIME 3.881% → WIN
