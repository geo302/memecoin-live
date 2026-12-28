---
near_miss: "NM-1559"
symbol: "Ollie"
contract: "0x2F49f6b23e4daAeCED3C2a5B863C0e10b7B23d47"
detected_at: "2026-12-17T18:43:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/70=1.19 (need >=2)"
margin_diff: -0.814
margin_diff_pct: -40.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.423
max_drawdown_pct: -15.253
chg_30m_pct: 2.423
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.931
hypothetical_outcome: "LOSS"
smart_wallet_count: 40
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1559 Ollie

Coin: [[Ollie-2f493d47]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/70=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +237% (need +50..+300), 1h +237% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,568 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/70=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.423%, max drawdown -15.253%, 30m change 2.423%, first touch SL, hypothetical exit STOP -16.931% → LOSS
