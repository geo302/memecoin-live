---
near_miss: "NM-1368"
symbol: "TAC"
contract: "0x9f370Ea2FecBb7dAE97e000916D0c367cA0e774c"
detected_at: "2026-12-17T07:34:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/62=1.10 (need >=2)"
margin_diff: -0.903
margin_diff_pct: -45.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.882
max_drawdown_pct: -11.949
chg_30m_pct: 10.882
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.692
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1368 TAC

Coin: [[TAC-9f37774c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/62=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $34,956 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/62=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.882%, max drawdown -11.949%, 30m change 10.882%, first touch SL, hypothetical exit STOP -13.692% → LOSS
