---
near_miss: "NM-2638"
symbol: "Frogboy"
contract: "0x028B6832CC971c7b9004A55a4DF929552Aa6699C"
detected_at: "2026-12-20T05:44:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 106/105=1.01 (need >=2)"
margin_diff: -0.99
margin_diff_pct: -49.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.749
max_drawdown_pct: 0.0
chg_30m_pct: 7.749
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.615
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2638 Frogboy

Coin: [[Frogboy-028b699c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 106/105=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.27 (need >=0.82)
- [[Rule F3]] PASS: liq $40,618 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 106/105=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.749%, max drawdown 0.0%, 30m change 7.749%, first touch neither, hypothetical exit F6_TIME 5.615% → WIN
