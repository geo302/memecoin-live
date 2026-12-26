---
near_miss: "NM-3163"
symbol: "SOLC"
contract: "0x27cd5DD41befCcB380bfA75b3E737D53cF34E71f"
detected_at: "2026-12-21T13:21:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/82=1.05 (need >=2)"
margin_diff: -0.951
margin_diff_pct: -47.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.702
max_drawdown_pct: 0.0
chg_30m_pct: 5.702
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.609
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3163 SOLC

Coin: [[SOLC-27cde71f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/82=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $41,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/82=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.702%, max drawdown 0.0%, 30m change 5.702%, first touch neither, hypothetical exit F6_TIME 3.609% → WIN
