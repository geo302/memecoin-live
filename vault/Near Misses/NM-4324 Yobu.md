---
near_miss: "NM-4324"
symbol: "Yobu"
contract: "0x3F1C6915276d21Bc094D96DCd478C4eEDeC684b4"
detected_at: "2026-12-24T12:45:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/53=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.319
max_drawdown_pct: 0.0
chg_30m_pct: 27.406
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.778
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4324 Yobu

Coin: [[Yobu-3f1c84b4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/53=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,660 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/53=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.319%, max drawdown 0.0%, 30m change 27.406%, first touch TP, hypothetical exit TP 25.778% → WIN
