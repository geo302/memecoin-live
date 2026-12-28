---
near_miss: "NM-4376"
symbol: "eˣball"
contract: "0x468D4038Bbf07848E1Cdb51eb41cD5519Cea2cA1"
detected_at: "2026-12-24T15:43:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/51=1.31 (need >=2)"
margin_diff: -0.686
margin_diff_pct: -34.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.49
max_drawdown_pct: 0.0
chg_30m_pct: 23.49
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.045
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4376 eball

Coin: [[eball-468d2ca1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/51=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +235% (need +50..+300), 1h +235% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $42,395 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/51=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.49%, max drawdown 0.0%, 30m change 23.49%, first touch TP, hypothetical exit TP 21.045% → WIN
