---
near_miss: "NM-2100"
symbol: "TOGI"
contract: "0x70124514636d0f23008E504df03b812491C3fd13"
detected_at: "2026-12-19T02:37:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 132/80=1.65 (need >=2)"
margin_diff: -0.35
margin_diff_pct: -17.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.701
max_drawdown_pct: 0.0
chg_30m_pct: 5.701
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.608
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2100 TOGI

Coin: [[TOGI-7012fd13]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 132/80=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +941% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.93 (need >=0.82)
- [[Rule F3]] PASS: liq $32,868 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 132/80=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.701%, max drawdown 0.0%, 30m change 5.701%, first touch neither, hypothetical exit F6_TIME 3.608% → WIN
