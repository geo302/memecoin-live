---
near_miss: "NM-3512"
symbol: "PAM"
contract: "0xB2785609aC3b2B93B43E36cd4D5D612eAF435501"
detected_at: "2026-12-22T10:30:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 606/450=1.35 (need >=2)"
margin_diff: -0.653
margin_diff_pct: -32.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -85.27
chg_30m_pct: -84.381
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.636
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3512 PAM

Coin: [[PAM-b2785501]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 606/450=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +83.09% (need +50..+300), 1h +1110% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.44 (need >=0.82)
- [[Rule F3]] PASS: liq $25,535 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 606/450=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -85.27%, 30m change -84.381%, first touch SL, hypothetical exit STOP -17.636% → LOSS
