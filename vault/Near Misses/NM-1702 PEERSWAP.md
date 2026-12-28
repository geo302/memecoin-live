---
near_miss: "NM-1702"
symbol: "PEERSWAP"
contract: "0xD0Ffe5a1B7f43Eb7db4571c8CE2C78029387C6a4"
detected_at: "2026-12-18T05:46:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/82=1.07 (need >=2)"
margin_diff: -0.927
margin_diff_pct: -46.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.801
max_drawdown_pct: 0.0
chg_30m_pct: 6.801
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.686
hypothetical_outcome: "WIN"
smart_wallet_count: 40
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1702 PEERSWAP

Coin: [[PEERSWAP-d0ffc6a4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/82=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $36,604 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/82=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.801%, max drawdown 0.0%, 30m change 6.801%, first touch neither, hypothetical exit F6_TIME 4.686% → WIN
