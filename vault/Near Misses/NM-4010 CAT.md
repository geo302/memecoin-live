---
near_miss: "NM-4010"
symbol: "CAT"
contract: "0x348649dA8C178Fc5e4D5228EDf916156f45f4167"
detected_at: "2026-12-23T18:33:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/58=1.31 (need >=2)"
margin_diff: -0.69
margin_diff_pct: -34.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.632
max_drawdown_pct: 0.0
chg_30m_pct: 48.632
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.688
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4010 CAT

Coin: [[CAT-34864167]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/58=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $40,121 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/58=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.632%, max drawdown 0.0%, 30m change 48.632%, first touch TP, hypothetical exit TP 26.688% → WIN
