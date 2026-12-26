---
near_miss: "NM-4838"
symbol: "PEPE++"
contract: "0x741bf360ce9712e8918A3fF98E2778d16425CB1B"
detected_at: "2026-12-25T19:57:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/45=1.31 (need >=2)"
margin_diff: -0.689
margin_diff_pct: -34.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.551
max_drawdown_pct: 0.0
chg_30m_pct: 1.551
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.46
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4838 PEPE

Coin: [[PEPE-741bcb1b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/45=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $40,072 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/45=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.551%, max drawdown 0.0%, 30m change 1.551%, first touch neither, hypothetical exit F6_TIME -0.46% → LOSS
